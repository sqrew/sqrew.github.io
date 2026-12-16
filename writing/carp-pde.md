---
layout: default
title: "carp-pde: A Compile-Time 3D Sparse Cut-Cell PDE Compiler in Carp Lisp"
---

# carp-pde: A Compile-Time 3D Sparse Cut-Cell PDE Compiler in Carp Lisp

Walking a single Lisp s-expression at compile time to emit both `-O3` C99 CPU kernels and `@workgroup_size(4, 4, 4)` shared-memory WebGPU compute shaders.

<div class="tech-tags">
  <span class="tech-tag">Carp Lisp</span>
  <span class="tech-tag">Compile-Time Macros</span>
  <span class="tech-tag">C99</span>
  <span class="tech-tag">WebGPU / WGSL</span>
  <span class="tech-tag">FP16 pack2x16float</span>
  <span class="tech-tag">Galerkin Multigrid</span>
  <span class="tech-tag">Cut-Cell FVM</span>
</div>

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-number">1 Macro</span>
    <span class="stat-label">Emits C99 + WGSL</span>
  </div>
  <div class="stat-card">
    <span class="stat-number">50% VRAM</span>
    <span class="stat-label">FP16 pack2x16float Mode</span>
  </div>
  <div class="stat-card">
    <span class="stat-number">0 Bytes</span>
    <span class="stat-label">Vacuum &amp; Folded Equilibrium</span>
  </div>
  <div class="stat-card">
    <span class="stat-number">157 / 157</span>
    <span class="stat-label">CPU &harr; RX 580 Parity Tests</span>
  </div>
</div>

---

* TOC
{:toc}

---

## Why a Lisp PDE Compiler?

Writing a fast 3D partial differential equation solver for the GPU usually means writing the exact same physics **twice**:

1. Once in **C or Rust** so you have a deterministic CPU reference, native `--log-memory` tests, and host-side boundary coupling.
2. Once in **WGSL / GLSL / CUDA** with manual `var<workgroup>` halo apron loads, ping-pong bind groups, half-precision bitpacking, Runge–Kutta stage blending, and parallel workgroup reductions.

Every time you tweak a flux term or boundary condition, you edit two languages and pray they don't silently diverge.

**[carp-pde](https://github.com/sqrew/carp-pde)** (~11.6k LOC, built on [carp-blas](https://github.com/sqrew/carp-blas) and [carp-mlas](https://github.com/sqrew/carp-mlas)) eliminates the duplication by treating the PDE law itself as data. Because [Carp](https://github.com/carp-lang/Carp) is a GC-free, borrow-checked Lisp with compile-time `defndynamic` macros that emit standalone C99, one `defpde` form compiles simultaneously into an inline `-O3` C99 kernel and a Dawn/Tint-strict WebGPU compute shader.

---

## What It Looks Like

`carp-pde` is completely domain- and unit-blind. A 3D quantum Schr&ouml;dinger wavepacket with 2-stage Shu–Osher Runge–Kutta (`SSP-RK2`), or 3D Maxwell electromagnetism packed into half-precision `pack2x16float` (`50%` VRAM), is under ten lines of Carp:

```clojure
(load "../carp-pde/carp-pde.carp")

;; 1. 3D Quantum Schrodinger Wavepacket (SSP-RK2 -> C99 + WebGPU)
(defpde SchrodingerRK2
  [:channels   [psi-r psi-i pot]
   :params     [hbar]
   :integrator :rk2]
  (dt! psi-r (+ (* (* -0.5 hbar) (laplacian psi-i)) (* pot psi-i)))
  (dt! psi-i (- (* (*  0.5 hbar) (laplacian psi-r)) (* pot psi-r))))

;; 2. Half-Precision (50% VRAM) 3D Maxwell Electromagnetism
(defpde MaxwellEM
  [:channels [ex ey ez bx by bz]
   :params   [c-light damp]
   :storage  :f16]
  (dt! ex (- (* c-light (curl-x bx by bz)) (* damp ex)))
  (dt! ey (- (* c-light (curl-y bx by bz)) (* damp ey)))
  (dt! ez (- (* c-light (curl-z bx by bz)) (* damp ez)))
  (dt! bx (* (neg c-light) (curl-x ex ey ez)))
  (dt! by (* (neg c-light) (curl-y ex ey ez)))
  (dt! bz (* (neg c-light) (curl-z ex ey ez))))
```

When a system needs elliptic projection, multigrid Poisson solves, or co-moving window transport between explicit steps, `defpipeline` compiles the entire multi-stage loop to both CPU and VRAM-resident WebGPU:

```clojure
;; Sharp Free-Surface Volume-of-Fluid + GPU Multigrid Chorin Projection + Zero-Copy ALE
(defpipeline VofLiquidPipe
  [:channels [alpha vx vy vz p divscratch]
   :solver   VofLiquidPde]
  (step-pde! 1)
  (project-incompressible-mg! vx vy vz p divscratch 2 3)
  (recenter-ale! alpha 1))
```

---

## Four Core Tricks Under the Hood

### 1. Sparse `4×4×4` Bricks & `FOLD_BIT` Equilibrium Folding

Grids in `carp-pde` don't allocate dense `N³` arrays. Space is partitioned into `4×4×4` (`64`-voxel) bricks backed by a power-of-two `RingPool`:

- **Empty space (`dir[bi] == 0`)**: Consumes `0` bytes and dispatches `0` GPU workgroups, and quiescent bricks automatically garbage-collect back to `0` slots when waves ring down below `sleep-eps`.
- **Solid obstacle folding**: 100%-solid `4×4×4` obstacle bricks fold inline into the directory pointer's `FOLD_BIT` (`0` pool slots), while 1-voxel-thick cut-cell walls block `100%` of fluid/wave leakage.
- **Non-zero equilibrium state-palette folding (`CPDE_STATE_FOLD_TAG`)**: Even *non-zero* uniform regions (like a calm pressurized gas chamber or uniform background potential) fold into a 64-entry multi-channel state palette (`0` pool slots, `0` active workgroups), automatically waking and unfolding when a wavefront arrives at their 18-neighbor frontier.

### 2. Auto-Promoted `6×6×6` &rarr; `8×8×8` Workgroup Shared-Memory Aprons

Each active brick maps to one `@workgroup_size(4, 4, 4)` (`64`-thread) WebGPU workgroup. At compile time, `pde_compiler.carp` walks the s-expression AST:

- Standard stencils (`laplacian`, `laplacian19` isotropic, `grad-x/y/z`, `curl-x/y/z`, Rusanov `div-upwind`, `div-cond`, `div-thermal`, `joule-heat`, Godunov `eikonal-pos/neg`, `redist-sdf`) emit a **`6×6×6` (`216`-cell)** `var<workgroup>` LDS apron (`±1` halo).
- If the AST uses 2nd-order TVD `div-muscl` (Van Leer Monotonized-Central slope limiter), Donor–Acceptor interface-compressing `div-vof`, `advect2`, or 4th-order `biharmonic` (&nabla;⁴, e.g. Cahn–Hilliard spinodal decomposition), the compiler automatically promotes both C99 and WGSL kernels to an **`8×8×8` (`512`-cell)** `±2` apron.
- In `:storage :f16` mode, pairs of channels pack into `u32` words via `pack2x16float` in global VRAM (`50%` bandwidth & memory), unpack into `f32` LDS registers for full-precision stencil math, and reduce 27-bit neighbor wake masks and `(cfl-speed! ...)` Courant limits in shared memory before writing back.

### 3. Built-In Multigrid, Chorin Projection, Eikonal & Vacuum FMM

Explicit stencils alone choke on elliptic constraints and long-range fields, so `carp-pde` ships domain-blind companions:

- **Elliptic & Stiff Implicit Solvers**: 4-level algebraic CPU `AMG-MGCG` (`solve-helmholtz-pcg!`), Red-Black `SOR`, and **2-level GPU Galerkin Multigrid** (`solve-helmholtz-mg-resident!`) using 64-bit bitwise `SWAR` intra-brick connected-component masks so thin 1-voxel conductors or cut-cell bulkheads never leak across disconnected sub-volumes inside the same `4×4×4` brick.
- **Incompressible & Geodesic Solvers**: Adjoint-consistent cut-cell Chorin–Temam Helmholtz–Hodge projection (`project-incompressible!`) and Zhao 8-octant Fast-Sweeping / GPU Godunov Eikonal relaxation (`|∇T| = 1 / F(x)` around labyrinths and refractive media).
- **Programmable 256-Material LUT & Conjugate `:solid-channels`**: Per-material signed property table (`(mat-prop 0..2)` + opt-in medium breakdown) synced across CPU and WGSL, plus `:solid-channels` allowing designated fields (like heat or electric potential) to conduct *through* `solid = 1` walls while mass/momentum channels stay sealed.
- **Vacuum-Bridging `1/r` FMM (`pde_multiscale.carp`)**: Couples multiple `PdeGrid` patches of different physical origins and voxel spacings `cell-h` across `0`-byte unallocated vacuum via `carp-mlas` (`MlasTree`) for open-space gravity, electrostatics, and 3D Biot–Savart magnetic/vorticity induction (`∇ × B = μ₀ J`).

### 4. Zero-Stall Browser Execution (`CpdeAsyncSession`)

Synchronous GPU buffer readbacks destroy browser `requestAnimationFrame` loops. `carp-pde/pde_wgpu_async.h` batches multi-stage `Euler` / `SSP-RK2` / `SSP-RK3` substeps, a compact active-brick DMA gather shader (`cs_cpde_gather`), and staging copies into **one single `WGPUCommandEncoder`** per frame, harvesting frontier wake/sleep masks asynchronously via triple-buffered non-blocking `MapRead` rings with monotonic epoch validation.

---

## Where `carp-pde` Has Room to Grow

Six concrete directions sit cleanly inside `carp-pde`'s scope without polluting it with application logic:

1. **Full `defpipeline` inside `CpdeAsyncSession`**: Encoding GPU Galerkin Multigrid V-cycles, Chorin projection, and zero-copy ALE brick-pointer shifts inside the same single-encoder non-blocking `MapRead` loop as explicit bursts so browser WASM apps get zero-stall elliptic + incompressible pipelines.
2. **Smooth sub-cell embedded boundaries**: Upgrading binary `0/1` staircase obstacle masks to Colella–Johansen cut-cell volume and face-aperture fractions (`κ, α_f ∈ [0, 1]` from an SDF channel, with small-cell flux redistribution) for 2nd-order smooth reflection off curved geometry and nozzles.
3. **Berger–Colella `2:1` Adaptive Mesh Refinement (`AMR`)**: Adding conservative coarse–fine face flux matching (*refluxing*) and prolongation ghosts across nested `PdeGrid` patches so shock fronts and free surfaces refine `cell-h` locally.
4. **Declarative IMEX & pointwise exponential integrators**: Adding `(relax! ch target rate)` (exact `exp(-rate * dt)` unconditional stability for stiff damping/reactions) and `(dt-implicit! ch kappa)` (automatic implicit Multigrid Helmholtz splitting for high-viscosity / stiff-diffusion systems).
5. **Staggered MAC / Yee lattices & `> 8` channels**: Supporting face-staggered fluid velocities and edge-staggered electromagnetic fields (eliminating pressure checkerboarding and preserving `∇ · B = 0` by construction) while lifting the 8-channel cap for multi-species kinetics and neural PDEs.
6. **Compile-time differentiable PDEs (symbolic adjoint codegen)**: Because `pde_compiler.carp` already holds the symbolic Lisp AST of the stencil at compile time, generating companion discrete-adjoint kernels (`backward-cpu!` + `backward.wgsl` for `∂L/∂u₀`, `∂L/∂params`, `∂L/∂mat_lut`) turns `carp-pde` into a zero-Python, GPU-resident inverse-design and topology-optimization engine.

---

<div class="featured-card">
  <h3><a href="https://github.com/sqrew/carp-pde">Explore carp-pde &amp; See It Running Live</a></h3>
  <p class="card-tech">Source on GitHub &middot; Live 6-Solver WebGPU Showcase</p>
  <p>Browse the macro compiler and 157-assertion CPU/GPU parity suite on GitHub, read how six <code>carp-pde</code> solvers couple together in <a href="tmblas-voxels">the TMBLAS Voxels deep dive</a>, or launch the live browser sandbox directly.</p>
  <div style="display: flex; gap: 1.25rem; flex-wrap: wrap;">
    <a href="https://github.com/sqrew/carp-pde" class="card-link">GitHub: sqrew/carp-pde &rarr;</a>
    <a href="../tmblas-voxels/" class="card-link">Run Live WebGPU Demo &rarr;</a>
  </div>
</div>

---
layout: default
title: "TMBLAS Voxels: Multiscale 6-DOF Voxels & Continuum PDEs in 1.3 MB of Compiled Lisp"
---

# TMBLAS Voxels: Multiscale 6-DOF Voxels & Continuum PDEs in 1.3 MB of Compiled Lisp

Building a zero-GC Lisp-to-WebGPU physics and continuum PDE sandbox spanning nine orders of spatial magnitude — from a 1.2 km 68.7-billion-voxel fractal megastructure down to a 1 &micro;m spinning astrolabe.

<div class="tech-tags">
  <span class="tech-tag">Carp Lisp</span>
  <span class="tech-tag">C99</span>
  <span class="tech-tag">WebAssembly</span>
  <span class="tech-tag">WebGPU / WGSL</span>
  <span class="tech-tag">80B CWBVH8</span>
  <span class="tech-tag">16B Cyclic HashDAG</span>
  <span class="tech-tag">Declarative PDEs</span>
  <span class="tech-tag">Dual-Tree FMM</span>
  <span class="tech-tag">6-DOF AVBD</span>
</div>

<div class="stats-grid">
  <div class="stat-card">
    <span class="stat-number">1.3 MB</span>
    <span class="stat-label">Compiled WASM Binary</span>
  </div>
  <div class="stat-card">
    <span class="stat-number">68.7B</span>
    <span class="stat-label">Cyclic HashDAG Voxels (16 B)</span>
  </div>
  <div class="stat-card">
    <span class="stat-number">10<sup>9</sup> : 1</span>
    <span class="stat-label">Live Spatial Span (1.2 km &rarr; 1 &micro;m)</span>
  </div>
  <div class="stat-card">
    <span class="stat-number">0 Bytes</span>
    <span class="stat-label">Vacuum &amp; Folded Room Cost</span>
  </div>
</div>

<div class="featured-card">
  <h3><a href="../tmblas-voxels/">Try It Live in Your Browser</a></h3>
  <p class="card-tech">Zero Install &middot; Client-Side WebGPU + WebAssembly</p>
  <p>Everything described in this article is running live on static GitHub Pages. Press <strong>L</strong> to blow a 1-voxel Obsidian fuse, <strong>J</strong> + <strong>Y</strong> to ignite a pressurized SS13 Plasma chamber and watch Newton's-third-law rocket thrust spin a breached hull, <strong>Tab</strong> to walk upside-down on a tumbling asteroid in Mag-Boots, or scroll-zoom down to 1 &micro;m.</p>
  <a href="../tmblas-voxels/" class="card-link">Launch TMBLAS Voxels Demo &rarr;</a>
</div>

---

* TOC
{:toc}

---

## The Problem With Voxel Engines

Almost every real-time 3D voxel engine quietly picks **one** axis of reality and fakes the rest:

1. **Sparse DAG / SVO renderers** draw billions of static voxels at 60 FPS, but nothing moves, fractures, conducts heat, or holds gas pressure.
2. **Cellular-automata sandboxes** (*Noita* in 2D, falling-sand grids in 3D) give wonderful emergent alchemy inside a fixed local box, but struggle with true 6-DOF rigid-body torque, continuous sub-voxel surfaces, conservation-law shockwaves, and large spatial scales.
3. **Rigid-body voxel destruction engines** shatter buildings into 6-DOF debris, but treat air as empty nothingness — no compressible blowdown jets, no refractive boiling water/magma phase change, no elastic stress waves, and no zooming down into the microscopic grain of a shard.

**TMBLAS Voxels** started from a simple refusal to pick just one lane: *what data structures and compiler primitives do you need so that billion-voxel sparse geometry, 6-DOF rigid-body mechanics, arbitrary multiscale zoom, and real 3D continuum PDEs share the exact same memory representation at 60 FPS inside a browser tab?*

---

## Why Carp Lisp &rarr; C99 &rarr; WebAssembly + WebGPU?

Writing a real-time multiphysics engine in Lisp sounds unhinged until you look at [Carp](https://github.com/carp-lang/Carp):

- **Zero garbage collector, deterministic ownership**: Carp uses Rust-style static borrow checking and linear lifetimes (`--log-memory` verifies `0` leaked allocations across the entire test suite), emitting clean, flat `-O3` C99 structs and arrays.
- **One codebase, native Vulkan + browser WASM**: Native builds link against `clang -O3` and Dawn/Vulkan for headless GPU verification on a Radeon RX 580; browser builds run `emcc -O3` over the generated C99 to produce a `1.3 MB` `.wasm` bundle with zero server backend.
- **Compile-time Lisp macros (`defndynamic`) as a shader & kernel compiler**: Because Carp macros execute full s-expression AST transforms at compile time, a single 30-line declarative PDE specification (`defpde`) compiles *simultaneously* into a vectorized `-O3` C99 CPU kernel and a Dawn/Tint-strict `@workgroup_size(4, 4, 4)` shared-memory WGSL compute shader.

### The 11-Library Modular Stack

Rather than tangling engine primitives with game rules, I split the underlying machinery into **11 domain- and unit-blind Carp libraries**, keeping `tmblas_voxels` (`~27k` LOC) strictly as the flagship multiphysics showcase on top:

```text
                       ┌──────────────────────────────────────────┐
                       │              tmblas_voxels               │
                       │  6 Domain PDEs · 12 Multiscale Tools ·   │
                       │  CWBVH8 + Volfog Raymarcher (1.3MB WASM) │
                       └────────────────────┬─────────────────────┘
               ┌────────────────────────────┼────────────────────────────┐
               ▼                            ▼                            ▼
     ┌───────────────────┐        ┌───────────────────┐        ┌───────────────────┐
     │    carp-tmblas    │        │     carp-pde      │        │ carp-blas-physics │
     │ Pockets · FMM ·   │        │ defpde Compiler · │        │ Inertia · Fracture│
     │ 16x Pocket Plugs  │        │ Multigrid · Async │        │ BlasJoint · AVBD  │
     └────┬────┬────┬────┘        └────┬─────────┬────┘        └───┬─────┬─────┬───┘
          │    │    │                  │         │                 │     │     │
          ▼    │    ▼                  │         ▼                 ▼     ▼     ▼
   ┌───────────┴┐ ┌───────────────┐    │   ┌───────────┐  ┌────────────┐ ┌─────────────────┐
   │ carp-tlas  │ │ carp-sdf-blas │    │   │ carp-mlas │  │carp-coords │ │ carp-physics-3d │
   │ 80B CWBVH8 │ │ SdfBaker · WoS│    │   │ Dehnen FMM│  │InfinitePos │ │ AVBD · Joints   │
   └─────┬──────┘ └───────┬───────┘    │   └─────┬─────┘  └────────────┘ └─────────────────┘
         │                ▼            │         │
         │          ┌──────────┐       │         │
         │          │ carp-csg │       │         │
         │          └──────────┘       │         │
         └──────────────┬──────────────┴─────────┘
                        ▼
               ┌─────────────────┐
               │    carp-blas    │
               │ PyramidBlas64 · │
               │ Cyclic HashDAG  │
               └────────┬────────┘
                        ▼
               ┌─────────────────┐
               │    carp-slab    │
               │ RingPool · f16  │
               └─────────────────┘
```

| Library | Role in the Stack |
|---------|-------------------|
| **[carp-slab](https://github.com/sqrew/carp-slab)** | Power-of-two GPU-uploadable `RingPool` & `SlabPool` allocators, WGSL atomic allocators, and NaN-safe IEEE-754 `pack2x16float` C99 interop (`carp_interop.h`). |
| **[carp-coords](https://github.com/sqrew/carp-coords)** | Sterbenz-exact bi-infinite coordinates (`InfinitePos`, `InfiniteScale`) eliminating `f32`/`f64` origin Precision loss across arbitrary scale octaves. |
| **[carp-csg](https://github.com/sqrew/carp-csg)** | Unboxed `CSG`, material-tagged `MatSDF`, and dual CPU/WGSL `Sdf` combinators. |
| **[carp-blas](https://github.com/sqrew/carp-blas)** | Payload-agnostic `64-tree` sparse `4×4×4` brick hierarchy (`PyramidBlas64`), `FOLD_BIT` constant-brick folding, 16-byte cyclic `HashDag64`, and 30-bit `BlasVoxel` codecs. |
| **[carp-sdf-blas](https://github.com/sqrew/carp-sdf-blas)** | Narrowband C99/Carp `SdfBaker`, sparse CSG deltas, and Walk-on-Spheres boundary integral solvers. |
| **[carp-tlas](https://github.com/sqrew/carp-tlas)** | Multiscale world-space Top-Level Acceleration Structure (`TLAS`) and **80-byte 8-wide compressed BVH (`CWBVH8`)** for stack-priority GPU raymarching. |
| **[carp-mlas](https://github.com/sqrew/carp-mlas)** | Mid-Level Acceleration Structure: Dehnen `O(N)` Dual-Tree Fast Multipole Method (`MlasFmm`), local `O(1)` Taylor field grids, and 3D Biot–Savart Kelvin `MlasVortexCloud` rings. |
| **[carp-physics-3d](https://github.com/sqrew/carp-physics-3d)** | Augmented Vertex Block Descent (`AVBD`) coupled constraint solver, geometric-center bilateral/motor/breakable `joints.carp`, BVH, and GJK/EPA. |
| **[carp-blas-physics](https://github.com/sqrew/carp-blas-physics)** | Exact parallel-axis bitwise voxel inertia tensors, topological island fracture, voxel narrowphase, `BlasJoint`/`BlasAVBD`, and scale-invariant `BlasBlueprint`s. |
| **[carp-pde](https://github.com/sqrew/carp-pde)** | Compile-time `defpde` & `defpipeline` sparse cut-cell 3D continuum PDE compiler (C99 + WGSL, `:f16`, `SSP-RK3`, 2-level GPU Galerkin Multigrid, `CpdeAsyncSession`, `PdeCoupling`). |
| **[carp-tmblas](https://github.com/sqrew/carp-tmblas)** | Unified `TLAS + MLAS + BLAS` multiscale pocket hierarchy, Equivalence-Principle free-fall frame transport, and `16×`-per-hop `TmblasPlugs`. |

---

## Multiscale Space Without `f32` Jitter (`1.2 km` &rarr; `1 µm`)

Standard 32-bit floats only carry 24 bits of significand (`~7` decimal digits). If your world origin sits at the center of a `1.2 km` megastructure (`1.2 × 10³ m`) and you zoom your camera down to a `1 µm` (`10⁻⁶ m`) gyroscope, `1.2 × 10³ + 10⁻⁶` rounds straight to `1.2 × 10³` in `f32` — vertices snap into a vibrating soup long before you reach micron scale.

### Camera-Rebased Coordinates & Equivalence-Principle Pockets

`tmblas_voxels` avoids global floating-point coordinates altogether:

1. **Camera-centric GPU rebasing**: Positions live in `carp-coords` (`InfinitePos` + `InfiniteScale`). Every frame before uploading `TlasInstanceGPU`, `Cwbvh8NodeGPU`, `MlasNodeGPU`, and `AtmosVolume` OBBs, transforms are rebased relative to `(cam-pos, cam-scale)` in high-precision host arithmetic so the GPU raymarcher *always* operates near `(0, 0, 0)` with unit-order `f32` extents.
2. **Co-moving Equivalence-Principle pockets**: Instead of throwing micro-objects into a macro broadphase, nested scale tiers live in co-moving `TmblasPocket`s. In the demo, Bookmark `3` (`16 mm` Shard Vault) is a miniature laboratory pocket riding *inside* an orbiting, tumbling macro asteroid shard. `carp-mlas` evaluates the external Dual-Tree multipole expansion (`M2L`), subtracts the host shard's rigid free-fall acceleration, and feeds the exact **tidal gravity residual** into the micro-pocket.
3. **Scale-covariant Chrono-Scale**: Acoustic/orbital Courant limits scale proportionally with spatial gauge `s`. Time dilation (`Chrono-Scale`) automatically scales pocket simulation `dt` smoothly as you scroll-zoom across orders of magnitude (`1.0×` at `1 m`, slowing into micro-time as you descend toward `1 µm` so kHz-rate micro-mechanisms remain observable and interactive).

### 68.7 Billion Voxels in One 16-Byte Cyclic `HashDag64` Node

Bookmark `5` zooms out to a `1.2 km` Gilded Amethyst **Menger Megastructure** (`4,096³ = 68,719,476,736` effective voxels). Storing that densely at 4 bytes/voxel would take **274 GB of VRAM**.

Because a Menger sponge is self-similar across `4×4×4` octaves (`64-tree` fanout), `carp-blas`'s `HashDag64` represents the entire uncarved `4,096³` fractal as **a single 16-byte node whose 48 active child slots point cyclically back to itself**:

- **Raymarching cost**: Stackless / tiny-stack `64-tree` traversal with a `1-CLZ` cone-LOD cutoff (`u.params2.y = cone_tan`) so distant megastructure walls resolve in a handful of bitmask operations instead of aliasing or tanking framerate.
- **Copy-on-Write (`CoW`) destructibility**: Firing the Laser Slicer or an explosion into the cyclic Menger sponge doesn't forbid edits — `HashDag64` path-copies *only* the touched 16-byte ancestor chain into unique nodes while the untouched billions of voxels continue sharing the original 16-byte cycle, followed by `HashDag64.compact-pool!` garbage collection.

### `16×`-per-Hop Telescoping Pocket Plugs

What if you walk up to a normal `1 m`-scale boulder, zoom in `16×` or `256×`, and want to engrave a microscopic circuit into its surface without upscaling the entire boulder to `1,024³`?

Tool `11` (`Telescoping Micro-Brush`, powered by `carp-tmblas/tmblas_plugs.carp`) implements **cascading `16×`-per-hop pocket plugs**:
- Aiming at any solid voxel punches a lossless `2×2×2` parent window (saving the 8 original parent words) and bakes a `64³` child `PyramidBlas64` (`16×` finer resolution per hop) via dual-cell trilinear `C¹` `sdf_q8` interpolation with a `0.35`-voxel skirt collar tucked under the surrounding parent surface (`0` visual seam moat).
- The child plug rigidly tracks the parent body's 6-DOF pose every substep; if you carve a micro-piece completely free of its collar, it spawns as an independent 6-DOF micro-spall rigid body, and when the 24-plug cache fills, the oldest untouched leaf plug evicts losslessly back into its parent's `2×2×2` window.

---

## The 30-Bit Matter Word & `FOLD_BIT` Quiescence

Every mutable volume in `tmblas_voxels` (`PyramidBlas64` geometry and `PdeGrid` continuum fields) is backed by `carp-blas`'s two-level `64-tree` brick directory over `carp-slab`'s `RingPool` (`4×4×4 = 64` voxels per brick, represented by `uint64_t` occupancy/solid/awake bitmasks).

Each `u32` directory entry reserves its top two bits for sparse folding, while each unfolded `BlasVoxel` packs **five physical attributes into a single 32-bit word**:

```text
  31  30  29   28  27        23  22       16  15        8  7         0
 ┌───┬───┬────────┬────────────┬────────────┬────────────┬────────────┐
 │   │ F │ phase  │ damage_q5  │  temp_q7   │   sdf_q8   │   mat_u8   │
 └───┴───┴────────┴────────────┴────────────┴────────────┴────────────┘
       │   2 bits    5 bits       7 bits       8 bits       8 bits
       │            (0..1.0)    (295..2840K) (-1.6..+1.6)  (0..255)
       └── FOLD_BIT (bit 30): when 1, the entire 4x4x4 brick is uniform
           and inline-encoded in bits 0..29 (consumes 0 RingPool slots!)
```

`FOLD_BIT` does double duty across both **solid geometry** and **continuum PDEs**:

1. **Empty vacuum (`dir[bi] == 0`)**: `0` `RingPool` slots, `0` GPU workgroups.
2. **Uniform solid interior bricks (`FOLD_BIT | payload30`)**: The core of a thick Basalt asteroid or Gold bar folds directly into its directory `u32` (`0` `RingPool` slots), unfolding on demand only along carved/heated narrowband surfaces.
3. **Non-zero equilibrium state-palette folding (`CPDE_STATE_FOLD_TAG`)**: In `carp-pde`, calm open rooms don't have to be vacuum to cost zero memory. A sealed station room pressurized to `460 kPa` at `298 K` folds its interior `4×4×4` gas bricks into a 64-entry multi-channel state palette (`0` `RingPool` slots, `0` active GPU compute workgroups!) while cut-cell wall bricks preserve-sleep in place with `0.0` mass/pressure drift. The instant a laser slices a 1-voxel hull breach, the boundary wakes and unfolds the room seamlessly into supersonic blowdown.

---

## `defpde`: One S-Expression, Two Compute Targets

Historically, adding a new 3D continuum solver to a WebGPU engine meant writing and debugging ~1,500 lines of boilerplate twice: once in C for native tests/CPU coupling, and once in WGSL with manual `var<workgroup>` halo apron loading, boundary conditions, ping-pong bind groups, and workgroup reductions.

`carp-pde` ([companion compiler write-up](carp-pde)) turns the PDE law itself into a declarative Lisp macro (`defpde`) and multi-stage solver macro (`defpipeline`):

```clojure
;; 1:1 Voxel-Resolution Solid Circuit Ohm's-Law + I^2*R Joule Heating + Fourier Conduction
;; Compiles simultaneously to -O3 C99 AND @workgroup_size(4,4,4) LDS WebGPU!
(defpde TmvElectroFusePde
  [:channels       [volt temp sdf]
   :solid-channels [volt temp sdf]
   :params         [k-therm k-joule]]
  (dt! temp (+ (* k-therm (div-thermal temp))
               (* k-joule (joule-heat temp volt))))
  (clamp-range! temp 0.0 5000.0))

(defpipeline TmvElectroFusePipe
  [:channels [volt temp sdf]
   :solver   TmvElectroFusePde]
  (solve-poisson-mg! volt :none temp true 3 3 1.48)
  (step-pde! 1))
```

At macro-expansion time (`defndynamic`), `carp-pde` inspects the operator AST and generates:
- **Automatic `6×6×6` &rarr; `8×8×8` LDS apron promotion**: Standard 2nd-order operators (`laplacian`, `laplacian19`, `div-upwind`, `div-cond`, `joule-heat`, `eikonal-solve`) allocate a `6×6×6` (`216`-cell) workgroup shared-memory apron; if the AST references 2nd-order TVD `div-muscl` (Van Leer Monotonized-Central limiter), Donor–Acceptor free-surface `div-vof`, or 4th-order `biharmonic` (&nabla;⁴), the compiler automatically widens both C99 and WGSL aprons to `8×8×8` (`512` cells).
- **50%-VRAM `:storage :f16` (`pack2x16float`) & `SSP-RK3`**: Setting `:storage :f16` packs channel pairs into 32-bit `pack2x16float` words in VRAM while still evaluating all stencil math in `f32` registers; `:integrator :rk3` emits 3-stage Shu–Osher strong-stability-preserving Runge–Kutta with lazy stage-0 snapshotting.
- **2-Level GPU Galerkin Multigrid with 64-bit SWAR wire isolation**: Elliptic solves (`solve-poisson-mg!`, `project-incompressible-mg!`) check intra-brick 6-connectedness via 64-bit bitwise SWAR dilation so two parallel 1-voxel Gold wires passing through the *same* `4×4×4` brick never leak voltage across an insulating gap during coarse restriction.

### The Six Live Continuum Solvers in `tmblas_voxels`

| Solver | Grid / Precision | Physical Law & Coupling |
|--------|------------------|-------------------------|
| **`TmvAtmosPde`** | `8 × 32³` `:f32` FVM | 8-channel `[rho, o2, steam, plasma, temp, vx, vy, vz]` compressible multi-species gas with **`0` stored pressure bytes** (`P = ρ R T` derived inline in registers), Arrhenius `SS13 Plasma + 2 O₂` fire, radiative cooling, hull-breach Venturi jets, Newton-3rd-law 6-DOF rocket thrust/torque wrenches, BLEVE thin-wall hoop-stress rupture, and two-way coupling with 3D Biot–Savart Kelvin vortex rings. |
| **`TmvDielectricEikonal`** | `32³` `:f32` Eikonal + MGCG | Solves inhomogeneous 3D cut-cell quadratic geodesic Eikonal breakdown (`|∇T| = 1 / F(x)`) around Basalt insulators onto Gold lightning rods and ionized plasma clouds, traces the streamer, solves variable-`σ` MGCG Ohm's law, and superheats gas by `+3,000 K` for thunderclap shockwaves. |
| **`TmvElectroFusePipe`** | `64³` `:f32` `:solid-channels` | Unpacks `PyramidBlas64` matter words via `PdeCoupling.sync-from-voxel-blas!`, solves 3D Multigrid voltage + `I²R` Joule heating directly inside solid conductors, Stefan-melts overloaded `mat 4` Obsidian fuses (`T > 1340 K`) while `mat 7` Gold leads (`T_melt = 1950 K`) hold, and physically cleaves 6-DOF circuits into separate bodies. |
| **`TmvSolidPde`** | `6 × 32³` `:f16` `SSP-RK3` | 8-channel `[ux, uy, uz, vx, vy, vz, dmg, th]` 3D Navier–Cauchy elastodynamics with **`0` stored 3×3 stress-tensor bytes** (all 6 Cauchy components, hydrostatic tension, `J₂` Von Mises shear, and asymmetric Drucker–Prager rock failure computed in registers). Accumulates Francfort–Marigo phase-field cracks, Miner–Paris fatigue, and thermoelastic quench spalling directly into `BlasVoxel` `damage_q5` (`bits 23..27`). |
| **`TmvParcelPde` & `TmvVofLiquidPipe`** | Co-moving ALE `32³`–`64³` | Multiphase `Water + Magma + Steam` parcels with pairwise bonk coalescence, boiling steam generation, volcanic Basalt crust forging when Water quenches Magma, Archimedes rigid-body buoyancy (`210 kg/m³` Emerald floats on Water; `1800 kg/m³` Aether Core floats on Magma), and `8×8×8`-apron `div-vof` + Multigrid Chorin projection. |
| **`TmvAcousticPde`** | `64³` `:f16` `SSP-RK2` | 19-point isotropic cut-cell acoustic wave equation (`O(k⁴)` isotropy, auto-CFL substepping, auto-recycles back to `0` active bricks when ringdown finishes). |

---

## 6-DOF Contraptions, Topological Fracture & Tools

Continuum physics is only half the fun if the solid world can't fight back:

- **Zero-pop topological voxel fracture**: Whenever a laser slice, explosion, thermoelastic crack, or melted Obsidian fuse disconnects a `PyramidBlas64` volume into multiple 6-connected islands, `BlasFracture.split-pyramid-islands!` extracts each component, recenters it on integer `4×4×4` brick boundaries (`0.000000` world-space pop!), recomputes exact multi-material parallel-axis inertia tensors (so a `4,500 kg/m³` Sculpted Gold counterweight shifts the center of mass away from `450 kg/m³` Basalt), and conserves linear + angular momentum (producing natural Dzhanibekov tennis-racket flips on asymmetric T-handles).
- **Carve-proof 6-DOF joints & `AVBD`**: `Weld`, `Ball-Socket`, `Hinge + Rotary Motor`, and `Slider/Piston + Linear Motor` constraints anchor to each body's immutable `PyramidBlas64` *geometric grid center* rather than its dynamic center of mass, solved via coupled 3×3 Delassus + Augmented Vertex Block Descent (`AVBD`) so `10,000:1` mass ratios and live laser carving never drift a physical hinge pin.
- **Scale-invariant `BlasBlueprint` contraptions**: Aiming Tool `9` (`Blueprint Rig`) at any jointed machine runs a graph-BFS across connected bodies and joints, packs every `PyramidBlas64` part into a `0`-slot snapshot normalized by bounding span, and lets you stamp working copies at **any** zoom scale — build a motorized rotor at `64 m` and stamp a working micron-scale copy next to the `1 µm` Gyro-Astrolabe.
- **Mag-Boots, Swept Laser Lance, Tractor & Zero-VRAM Scalar Beams**: Press `Tab` to clamp magnetic boots onto any curved or tumbling voxel surface (with look-pitch decoupled from surface zenith tracking so airborne jumps land cleanly on curved asteroids), sweep continuous 60-FPS planar laser cuts, sling or smoosh boulders together with the Tractor Beam, or scale rigid bodies up and down in `O(1)` (`0` extra VRAM, exact `m ~ s³` / `I ~ s⁵` covariance) with the Scalar Beam.

---

## War Stories: Three Bugs That Bit Back

### 1. The `+sdf_q8 > 0` Air-Halo Short-Circuit

To raymarch smooth sub-voxel surfaces (`Key N`) without blocky staircase normals, `PyramidBlas64.refresh-sdf-halo!` populates a 1–2 voxel exterior narrowband air halo (`sq > 128`, i.e. signed distance `d > 0`) tagged with the *nearest solid surface's `mat_id`* for smooth material blending.

When I first wired up 1:1 voxel-resolution `TmvElectroFusePipe` circuits — two thick Gold leads (`mat 7`) bridged by a 1-voxel-thin Obsidian fuse (`mat 4`) — the fuse refused to blow! Why? Because the exterior `+sdf_q8 > 0` air-halo cells enveloping the two Gold leads met across the narrow air gap around the fuse and carried `mat = 7` (Gold!). The Poisson solver happily routed 120 V around the resistive Obsidian fuse *through open air*. Isolating `mat_pool` in `PdeCoupling.sync-from-voxel-blas!` so conjugate solid solves strictly assign `mat = 0` whenever `sq > 128` immediately concentrated `100%` of `I²R` power back into the 1-voxel Obsidian neck and cleaved the circuit cleanly.

### 2. Killing Synchronous WebGPU Readback Stalls (`CpdeAsyncSession`)

In native Dawn/Vulkan tests, reading back a tiny metadata buffer (`dilation_mask` + `brick_peak` per active brick) after a compute burst takes microseconds. In a browser's multi-process WebGPU sandbox (`requestAnimationFrame`), *any* synchronous wait or per-substep `wgpuBufferMapAsync` stalls the IPC pipeline and craters framerate from 60 FPS into single digits during heavy explosions.

The fix (`carp-pde/pde_wgpu_async.h`) was `CpdeAsyncSession`:
- Pack an entire multi-substep `Euler` / `SSP-RK2` / `SSP-RK3` burst plus a compact active-brick DMA gather shader (`cs_cpde_gather`) and `CopyBufferToBuffer` into **one single `WGPUCommandEncoder`** per frame.
- Triple-buffer non-blocking `WGPUMapMode_Read` staging rings tagged with monotonic `gpu_epoch` counters so the CPU harvests completed frontier wake/sleep lifecycles asynchronously on subsequent frames with **zero blocking GPU fences** (and automatically discards stale readbacks if an LRU volume slot recycles mid-flight).

### 3. Keeping `carp-pde` Unit-Blind

Early on, while prototyping Tesla lightning arcs through superheated gas, I slipped a convenient shortcut into `carp-pde`'s material conductivity lookup: `if (m == 0 && temp_k > 1400.0) return 0.75 * u * u;`.

Two problems surfaced later:
1. Any *non-thermal* dimensionless PDE (quantum Schrödinger, acoustics, Wave-Lenia, Cahn–Hilliard) whose channel happened to exceed `1400.0` on medium `0` would mysteriously turn conductive if it touched `mat-sigma`.
2. During solid-circuit fuse blowouts, a glowing `2,500 K` solid Obsidian fuse heated adjacent `mat = 0` air cells past `1,400 K`, causing open air around a solid wire to start leaking current!

Doing a dedicated purity pass on `carp-pde` — removing hardcoded Kelvin thresholds in favor of opt-in `PdeGrid.set-medium-ionization!` (`0.0` / off by default), adding generic signed `(mat-prop 0..2)`, and moving all 30-bit `BlasVoxel` bitpacking and Stefan `tmelt_lut` melting out of `PdeGrid` into `PdeCoupling` — made both the library *and* the game cleaner at the same time.

---

## Where It's Headed Next

With the 11-library foundation clean and unit-blind, the next frontiers live squarely in emergent sandbox gameplay and cross-scale coupling:

1. **Closed-loop multiphysics contraptions (*SS13 &times; Besiege* in space)**: Every physical primitive is already live (motorized hinges/pistons, blowable `I²R` Obsidian fuses, `460 kPa` gas chambers, SS13 Plasma fuel, rocket-thrust breaches, blueprints). Wiring pressure-threshold and voltage-threshold joint triggers plus dedicated de Laval rocket-nozzle blocks turns the toybox into a contraption engineering game where players build self-staging plasma rockets, airlocks, and cannons.
2. **Full GPU residency for multiphase `FluidParcel` Z-slabs & adaptive fireball cone-LOD**: Promoting `TmvParcelPde` (`Water + Magma + Steam`) onto the same non-blocking `TmvPdeGpuBank` pipeline as `TmvAtmosPde` and `TmvSolidPde`, alongside dynamic volumetric cone-LOD inside overlapping explosion plumes.
3. **Cross-pocket continuum bridges**: Conservatively venting mass, heat, and momentum across pocket boundaries when a pressurized `16 mm` micro-vault breaches inside the `64 m` Geode atmosphere.
4. **Live WebAudio pickups from `TmvAcousticPde` & `TmvSolidPde`**: Sampling the live 3D acoustic pressure field at the camera — and sampling `TmvSolidPde` elastic hull vibrations through your clamped **Mag-Boots** — into an `AudioWorklet` ring buffer so outer space stays dead silent until you pressurize the airlock or feel an explosion rumble through the rock under your feet.

---

<div class="featured-card">
  <h3><a href="../tmblas-voxels/">Jump Into the Sandbox</a></h3>
  <p class="card-tech">Carp &middot; WebGPU &middot; WebAssembly &middot; Runs in Chrome / Edge / Dawn-WebGPU</p>
  <p>Grab the Laser Slicer, pressurize the Geode airlocks (<strong>J</strong>), leak some SS13 Plasma (<strong>Y</strong>), rig a motorized hinge contraption (<strong>7</strong> &rarr; <strong>8</strong> &rarr; <strong>9</strong>), or toggle Mag-Boots (<strong>Tab</strong>) and go for a walk on an asteroid.</p>
  <a href="../tmblas-voxels/" class="card-link">Run TMBLAS Voxels &rarr;</a>
</div>

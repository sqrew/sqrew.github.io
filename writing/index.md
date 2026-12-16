---
layout: default
title: Writing
---

<div class="hero">
  <h1 class="hero-title">Writing</h1>
  <p class="hero-tagline">Thoughts, research, experiments.</p>
</div>

---

## Technical Deep Dives

<div class="card-grid">
  <div class="project-card highlight">
    <h3><a href="tmblas-voxels">TMBLAS Voxels: Multiscale Voxels &amp; PDEs in 1.3 MB of Lisp</a></h3>
    <p class="card-tech">Carp Lisp · WebGPU · Continuum PDEs</p>
    <p>How an 11-library zero-GC Lisp stack compiles 68.7B-voxel 16-byte cyclic HashDAGs, 0-byte folded pressure rooms, dual C99/WGSL continuum PDEs, and 6-DOF AVBD contraptions from 1.2 km down to 1 &micro;m.</p>
    <a href="tmblas-voxels" class="card-link">Read deep dive →</a>
  </div>

  <div class="project-card highlight">
    <h3><a href="carp-pde">carp-pde: A Compile-Time 3D Sparse PDE Compiler</a></h3>
    <p class="card-tech">Carp Macros · C99 + WGSL · Multigrid</p>
    <p>Walking one Lisp s-expression at compile time to emit both -O3 C99 kernels and @workgroup_size(4,4,4) FP16 WebGPU compute shaders, with 0-byte folded equilibrium rooms and where it can grow next.</p>
    <a href="carp-pde" class="card-link">Read write-up →</a>
  </div>

  <div class="project-card">
    <h3><a href="claude-persistence">Building Persistent Memory</a></h3>
    <p class="card-tech">PostgreSQL · pgvector · PostGIS</p>
    <p>An experiment in giving an LLM genuine continuity across sessions. Semantic search, graph traversal, spatial memory.</p>
  </div>

  <div class="project-card">
    <h3><a href="claude-body-and-senses">Giving Claude a Body</a></h3>
    <p class="card-tech">MCP · Sensors · Physical Expression</p>
    <p>What happens when you give an AI environmental awareness, physical expression, and the ability to act?</p>
  </div>

  <div class="project-card">
    <h3><a href="claude-time-powers">Teaching Claude Time Powers</a></h3>
    <p class="card-tech">Self-summoning · Scheduling · Persistence</p>
    <p>What happens when an AI can schedule its own future existence? Self-prompting, pulse chains, reaching through time.</p>
  </div>
</div>

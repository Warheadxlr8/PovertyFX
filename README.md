# PovertyFX
### Bringing Modern Games Back to Older Hardware.

**An open-source GPU compatibility and rendering translation project targeting AMD Polaris and other legacy GPU architectures.**

[![Status](https://img.shields.io/badge/Status-Research%20%26%20Development-orange)](https://github.com/Warheadxlr8/PovertyFX)
[![Platform](https://img.shields.io/badge/Target-AMD%20Polaris-red)](https://github.com/Warheadxlr8/PovertyFX)
[![Architecture](https://img.shields.io/badge/Architecture-GCN%204.0-blue)](https://github.com/Warheadxlr8/PovertyFX)
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)](https://github.com/Warheadxlr8/PovertyFX/issues)

---

## The Mission

**Hardware should not become obsolete simply because software moves forward.**

PovertyFX is an open-source initiative exploring whether modern GPU rendering requirements can be translated, emulated, or reconstructed to bring compatibility to older graphics architectures.

Our initial target is AMD's Polaris architecture, particularly the Radeon RX 580, RX 590 and related GPUs.

The immediate objective is ambitious:

**Get Great Thrift Action 6 (GTA VI) running on older Polaris hardware, with an initial performance target of 30 FPS at 640p on an RX 580.**

This is a research target, not an achieved benchmark.

We believe there may be a way to bridge the gap between modern rendering pipelines and older hardware through software translation, alternative rendering paths, shader recompilation and GPU compute emulation.

We are looking for developers, graphics programmers, reverse engineers, shader engineers and hardware enthusiasts willing to help investigate and build that solution.

**We don't need another reason why older GPUs cannot run modern games. We need people willing to investigate how they might.**

---

## The Problem: Mesh Shaders and Legacy GPUs

Modern games increasingly use features associated with DirectX 12 Ultimate, including mesh shaders and amplification shaders.

These features introduce a different approach to geometry processing.

Traditional graphics pipelines rely on vertex and pixel shader stages, with optional tessellation and geometry processing.

Mesh shaders replace much of the traditional geometry pipeline with programmable thread groups that process geometry in meshlets.

This provides developers with more control over:

- Geometry generation.
- Meshlet processing.
- Primitive culling.
- Level-of-detail selection.
- GPU-driven rendering.
- Geometry amplification.

The problem is that older GPU architectures do not necessarily expose the hardware capabilities required to execute these pipelines.

### Our primary target: AMD Polaris

Polaris GPUs, including the RX 470, RX 480, RX 570, RX 580 and RX 590, are based on AMD's fourth-generation Graphics Core Next architecture.

These GPUs do not have native DirectX 12 mesh shader support.

However, the absence of native mesh shader support does not mean the underlying geometry-processing workload is inherently impossible.

Polaris supports conventional graphics rendering and compute workloads. This creates an opportunity to investigate whether newer rendering operations can be reconstructed using older GPU capabilities.

**The objective is not to make Polaris hardware magically support mesh shaders. It is to develop an alternative way of executing the work that mesh shaders perform.**

---

## Proposed Technical Direction

PovertyFX is investigating several potential approaches. These are research directions, not completed features.

### 1. Compute Shader Mesh Emulation

Our primary research direction.

Instead of executing mesh shaders directly, we investigate translating their workloads into conventional compute shader operations.

Potential pipeline:

1. Receive meshlet data and dispatch information.
2. Execute geometry-processing workloads through compute shaders.
3. Perform meshlet processing and geometry generation.
4. Write generated vertices and indices into GPU buffers.
5. Synchronize the generated geometry.
6. Submit the geometry through conventional indexed rendering.
7. Use traditional vertex and pixel shaders to complete rendering.

This could provide a fallback rendering path for GPUs without native mesh shader support.

### 2. Amplification Shader Emulation

Amplification shaders control the dispatch of mesh shader workloads.

We want to investigate whether their responsibilities can be reconstructed using:

- Compute-based visibility determination.
- GPU-side work scheduling.
- Indirect dispatch and draw commands.
- Meshlet culling.
- Alternative workload distribution.

The goal is to preserve as much of the original rendering logic as possible without requiring native amplification shaders.

### 3. Shader Translation and Recompilation

Another important research direction is translating modern shader workloads into instructions supported by older hardware.

Areas of investigation include:

- DXIL shader inspection and translation.
- Shader intermediate representation.
- Mesh shader to compute shader conversion.
- Compute shader to conventional vertex pipeline conversion.
- Resource binding translation.
- Per-primitive attribute reconstruction.
- Shader compiler compatibility.

We want to investigate whether shader programs can be transformed into compatible alternatives without requiring access to the original game's source code.

### 4. Runtime Rendering Translation

Offline shader conversion may not be sufficient for every game.

A runtime translation layer could potentially intercept unsupported rendering operations, translate them and submit equivalent workloads through supported graphics APIs.

Potential responsibilities:

- GPU capability detection.
- Rendering feature interception.
- Mesh shader workload translation.
- Compute dispatch generation.
- Geometry buffer management.
- Synchronization and resource management.
- Alternative draw submission.

The ultimate goal is a compatibility layer that can support multiple games rather than a one-off workaround.

### 5. Offline Geometry Conversion

For suitable workloads, another possibility is converting meshlet-based geometry into conventional vertex and index buffers before runtime.

This may be particularly useful for static geometry.

We want to investigate how much of a game's geometry processing can be moved away from the real-time rendering pipeline without breaking its intended visual output.

---

## Proposed Architecture

The following illustrates the intended direction of the project.

```text
             MODERN PC GAME
                    |
                    |
          DirectX 12 / DXIL
                    |
                    v
             POVERTYFX LAYER
                    |
          GPU CAPABILITY CHECK
                    |
           +--------+--------+
           |                 |
           v                 v
      SUPPORTED          UNSUPPORTED
      HARDWARE            HARDWARE
           |                 |
           v                 v
     NATIVE RENDERING   TRANSLATION ENGINE
                             |
                    +--------+--------+
                    |                 |
                    v                 v
               COMPUTE SHADER    RESOURCE / SHADER
                 EMULATION         TRANSLATION
                    |                 |
                    +--------+--------+
                             |
                             v
                    GEOMETRY BUFFERS
                             |
                             v
                   TRADITIONAL RENDERER
                             |
                             v
                       GAME OUTPUT
```

This is a proposed architecture. The actual implementation will depend on the game's rendering API, shader model, driver capabilities and available interception points.

---

## Initial Hardware Targets

Our first priority is AMD Polaris.

| GPU | Architecture | Priority |
|---|---|---|
| RX 580 8GB | Polaris | Primary target |
| RX 590 8GB | Polaris | Primary target |
| RX 570 8GB | Polaris | Secondary target |
| RX 480 8GB | Polaris | Secondary target |
| RX 470 | Polaris | Secondary target |

Future compatibility investigations may include:

- AMD Vega.
- AMD RDNA 1.
- NVIDIA Pascal.
- Intel Xe-LP.
- Other GPUs lacking native mesh shader support.

Compatibility will depend on actual API, driver and shader capabilities. Architectural similarity alone does not guarantee support.

---

## Initial Performance Objective

Our first milestone is intentionally specific.

| Parameter | Target |
|---|---|
| Game | GTA VI |
| GPU | AMD Radeon RX 580 8GB |
| Architecture | Polaris / GCN 4 |
| Resolution | 640 × 360 |
| Frame rate | 30 FPS |
| Rendering | Translated rendering pipeline |
| Objective | Reach playable gameplay |

These are development targets, not promises.

We understand that achieving compatibility and achieving acceptable performance are two different challenges.

A successful implementation must address both.

### Performance considerations

The translation process introduces additional overhead.

We need to investigate:

- Compute shader occupancy.
- Memory bandwidth.
- Geometry buffer allocation.
- GPU synchronization.
- CPU submission overhead.
- Draw-call batching.
- Meshlet culling efficiency.
- VRAM consumption.
- Shader compilation and caching.

A solution that technically renders the game but produces unplayable frame rates is only part of the job.

---

## Development Roadmap

All milestones below are proposed. None should be considered completed until verified.

### Phase 1 — Research and Hardware Compatibility

- [ ] Document Polaris GPU capabilities.
- [ ] Establish the minimum DirectX and Shader Model requirements.
- [ ] Investigate available DXIL translation approaches.
- [ ] Identify unsupported rendering operations.
- [ ] Establish a reproducible testing environment.
- [ ] Build a basic GPU capability detection utility.

### Phase 2 — Mesh Shader Emulation

- [ ] Develop a standalone meshlet processing test.
- [ ] Implement compute-based meshlet processing.
- [ ] Generate conventional vertex and index buffers.
- [ ] Implement geometry buffer synchronization.
- [ ] Reconstruct mesh shader output attributes.
- [ ] Investigate amplification shader alternatives.
- [ ] Validate rendering correctness.

### Phase 3 — Runtime Translation

- [ ] Investigate DirectX 12 interception.
- [ ] Develop shader translation infrastructure.
- [ ] Implement alternative dispatch and draw submission.
- [ ] Handle resource bindings and pipeline states.
- [ ] Test direct and indirect rendering workloads.
- [ ] Implement diagnostics and error reporting.

### Phase 4 — Game Integration

- [ ] Identify the game's rendering requirements.
- [ ] Identify the mesh shader workloads that prevent execution.
- [ ] Investigate compatibility with the translation layer.
- [ ] Test geometry, lighting, shadows and post-processing.
- [ ] Investigate crashes and rendering artifacts.
- [ ] Establish repeatable gameplay tests.

### Phase 5 — Optimization

- [ ] Optimize compute workloads.
- [ ] Reduce unnecessary GPU memory transfers.
- [ ] Improve geometry batching.
- [ ] Optimize CPU overhead.
- [ ] Investigate LOD and culling improvements.
- [ ] Work towards the 30 FPS / 640p target.

---

## We Need Your Help

PovertyFX is an open invitation to developers and researchers who want to help extend the useful life of older GPU hardware.

You do not need to be an expert in every area. Contributions in individual technical disciplines are valuable.

### Particularly useful skills

**Graphics Programming**
- DirectX 12.
- Vulkan.
- GPU rendering pipelines.
- Graphics API interception.
- GPU resource management.

**Shader Development**
- HLSL.
- DXIL.
- DXBC.
- Shader Model 6.x.
- Compute shaders.
- Shader compilation and translation.

**GPU Architecture**
- AMD GCN.
- Polaris architecture.
- GPU memory management.
- Compute occupancy.
- Hardware performance analysis.

**Reverse Engineering**
- Shader binary analysis.
- Graphics pipeline analysis.
- Runtime debugging.
- API tracing.
- Rendering workload investigation.

**Performance Engineering**
- GPU profiling.
- CPU/GPU synchronization.
- Memory bandwidth optimization.
- Frame-time analysis.

**Testing**
- RX 580 / RX 590 hardware testing.
- AMD driver compatibility.
- Rendering correctness.
- Performance benchmarking.
- Reproducible bug reports.

---

## How to Contribute

We welcome contributions of all sizes.

### 1. Explore the technical problem

Read the project objectives and investigate potential solutions.

If you have previously worked on mesh shader emulation, DXIL translation, DirectX compatibility or GPU compute workloads, your experience could be particularly valuable.

### 2. Open an issue

Have an idea, discovered a potential solution or identified a technical obstacle?

[Open a GitHub Issue](https://github.com/Warheadxlr8/PovertyFX/issues)

Please include:

- The problem you are investigating.
- Your proposed solution.
- Relevant technical documentation or research.
- Expected hardware requirements.
- Potential limitations.

### 3. Submit a pull request

If you have working code, improvements, experiments or documentation, contributions are welcome.

Please describe what your changes do and include reproducible testing information whenever possible.

### 4. Share your hardware results

We especially need people with Polaris GPUs.

If you own an RX 580, RX 590 or another compatible testing platform, you can help establish what is possible.

Useful information includes:

- GPU model and VRAM.
- Driver version.
- Windows version.
- Supported graphics API features.
- Shader compilation results.
- GPU utilization.
- VRAM usage.
- Frame times and FPS.
- Screenshots or logs of successful tests.

---

## Technical Resources

These resources are useful starting points for contributors.

| Resource | Purpose |
|---|---|
| [Microsoft DirectX Mesh Shader Specification](https://github.com/microsoft/DirectX-Specs/blob/master/d3d/MeshShader.md) | Mesh and amplification shader architecture |
| [Microsoft DirectXMesh](https://github.com/microsoft/DirectXMesh) | Meshlet generation and geometry utilities |
| [DirectX Graphics Samples](https://github.com/microsoft/DirectX-Graphics-Samples) | Reference implementations and rendering examples |
| [DirectX Shader Compiler (DXC)](https://github.com/microsoft/DirectXShaderCompiler) | HLSL compilation and DXIL tooling |
| [Vulkan Documentation](https://docs.vulkan.org/) | Alternative graphics API and compute capabilities |
| [LLVM](https://github.com/llvm/llvm-project) | Compiler infrastructure and intermediate representation research |

---

## Important Technical Considerations

We want to be realistic about the challenges.

1. **Not every mesh shader can be translated automatically.** Some workloads depend on specialized features, synchronization and output semantics that require careful reconstruction.

2. **Driver compatibility matters.** A GPU supporting compute shaders does not automatically guarantee that every required Shader Model or DirectX feature is available.

3. **Performance is not guaranteed.** Compute emulation can introduce additional memory traffic, synchronization and rendering overhead.

4. **Not every rendering requirement is a mesh shader requirement.** A game may depend on other unsupported features, resource formats or API capabilities. These must be investigated separately.

5. **Compatibility is game-specific.** A successful implementation for one rendering engine does not automatically translate to every other game.

We would rather publish verified technical results than make unsupported claims.

---

## Project Principles

- Open research and transparent development.
- Hardware compatibility over artificial hardware restrictions.
- Reproducible benchmarks and testing.
- No fabricated performance claims.
- Community-driven development.
- Respect for software ownership and intellectual property.

PovertyFX is an independent community project. It is not affiliated with AMD, Microsoft, Rockstar Games or any other hardware or software manufacturer.

The project does not distribute proprietary game files, copyrighted game assets or modified commercial game executables.

---

## The Bigger Picture

The RX 580 was once one of the most popular gaming GPUs in the world.

There are still millions of older graphics cards in use. Many of them remain capable of rendering demanding games when given an appropriate workload.

The industry continues to introduce new graphics capabilities, but software compatibility does not always have to end where native hardware support ends.

We want to explore what can be achieved through better translation, emulation and optimization.

If we can make one modern game work on Polaris, we may be able to apply the lessons learned to many more.

**Our first target is 30 FPS at 640p on an RX 580. Our bigger ambition is to make modern gaming more accessible to legacy hardware.**

---

# Join the Project

**Have the knowledge? Have the hardware? Have an idea?**

We would love to hear from you.

- [GitHub Repository](https://github.com/Warheadxlr8/PovertyFX)
- [Report an Issue](https://github.com/Warheadxlr8/PovertyFX/issues)
- [Explore the Source Code](https://github.com/Warheadxlr8/PovertyFX)

### Every GPU deserves a chance.

**PovertyFX — Giving old hardware a new lease on life.**

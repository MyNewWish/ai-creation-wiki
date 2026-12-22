# 全球开源游戏->图形->渲染引擎全景 (The global open-source landscape of game, graphics and rendering engines)

> Source: https://mp.weixin.qq.com/s/mZb_JNE0TEY_YNLwc9WtEA
> Collected: 2026-12-22
> Published: 2026-11-04 (WeChat account 工业进化论)

> **Note:** The post is the author's copyright and is not reproduced. It is an image post: a short caption plus four infographics (each supplied two or three times). This excerpt paraphrases them in English, keeping names, licences and numbers. Licence labels are the post's own and were not checked against each project.

## Caption

- The three terms are often used interchangeably, but there is a clear nested hierarchy and separation of concerns between them.
- Game engine: interaction and running the world (gameplay, physics, logic, audio-visual coordination).
- Graphics engine: spatial organisation and hardware scheduling (scene tree, frustum culling, multi-API abstraction, pipeline orchestration).
- Rendering engine: optics and pixel generation (light transport, shading models, material integration, image reconstruction).

## Infographic 1: hierarchy and comparison

- Nesting: game engine ⊃ graphics engine ⊃ rendering engine.
- Game engine solves "how to make an interactive game": gameplay, physics, animation, audio, AI/pathfinding (NavMesh), networking, editor, asset pipeline, GUI.
- Graphics engine solves "how to organise a 3D scene and feed the GPU efficiently": scene management and spatial trees (Octree/BVH), frustum and occlusion culling, virtual geometry streaming, Frame Graph scheduling, render hardware interface (RHI: Vulkan/DX12/Metal abstraction).
- Rendering engine solves "how to compute light data into final pixels": radiometry and the rendering equation; materials and shaders (PBR/BRDF/BSDF/subsurface); rasterisation and hardware ray tracing (ReSTIR); shadow algorithms (Shadow Map/PCSS/VSM); post-processing, denoising and super-resolution (TAA/NRD/DLSS/ACES).
- Comparison matrix:
  - Mindset: game designers, level designers, client logic programmers / engine architects, systems graphics programmers / algorithm scientists, shader experts, physical-optics researchers.
  - Input: player keys, controller input, game scripts, task state / camera matrices, scene object transforms, mesh bounding boxes / light parameters, vertices and triangles, material parameters, light paths.
  - Output: a complete interactive executable (Game App) / sorted GPU command stream and frame DAG / final 2D colour buffer (frame/pixel buffer).
  - Non-visual modules: yes (physics, sound, network, AI, UI, input) / none (focused on visual assets and spatial geometry lifecycle) / absolutely none (pure maths and shading, no spatial topology awareness).
  - Offline use: very little (apart from film virtual production, mostly real-time) / little (mostly real-time interaction or industrial geo simulation) / very wide (Hollywood film, industrial design and scientific visualisation rely heavily on offline rendering).

## Infographic 2: open-source game engines

Group 1, industrial / AAA full-featured open-source and source-available engines:
- Unreal Engine (Epic Games): C++; source-available, proprietary commercial EULA; Mass entity framework, Chaos physics, Blueprints, Nanite/Lumen; AAA console/PC, film virtual production, automotive and industrial digital twins.
- Open 3D Engine (O3DE, Linux Foundation): C++; Apache-2.0; from Amazon Lumberyard, rebuilt from CryEngine, modular Gem architecture, PhysX, Atom renderer, AZ component-entity framework; cross-platform AAA/AA, large open worlds, simulation.
- Godot Engine: C++/GDScript/C#; MIT; described as the world's most popular truly permissive open-source engine; node-and-scene-tree philosophy, separate 2D and 3D pipelines, mobile and desktop; indie, light 3D, polished 2D, cross-platform interactive apps.
- Flax Engine: C++/C#; MIT (fully open); Unity-like modern C++ engine with C# hot reload, full editor, PhysX, global illumination and ray tracing; small and medium indie teams shipping commercial PC/console games.

Group 2, modern lightweight / emerging-architecture engines:
- Bevy: Rust; MIT/Apache-2.0; pure ECS, fully data-driven, no traditional OOP inheritance, strong concurrency, WGPU-based renderer; data-driven indie developers, concurrency-sensitive sandbox games.
- Cocos Engine (Cocos Creator): C++/TypeScript; MIT; all-platform distribution, animation, physics and 2D/3D editor ecosystem, very small package and fast startup; WeChat mini games, mobile casual, light 3D native mobile.
- Stride (formerly Xenko): C#; MIT; pure .NET high-performance 3D engine with advanced rendering (PBR, ray tracing in beta) and Roslyn-based real-time script compilation; commercial interactive and game projects tied to C#/.NET.
- Wicked Engine: C++; MIT; individually maintained high-performance engine on modern DX12/Vulkan with full software and hardware ray tracing; graphics algorithm learning and performance prototypes.

## Infographic 3: open-source graphics engines

- Definition: a graphics engine is foundational software focused on 3D scene organisation and efficient rendering, providing scene management, render pipeline and resource management. Flow: 3D scene (models/materials/animation) → graphics engine (scene graph, render pipeline, RHI abstraction) → high-quality 3D image (real-time/offline).
- OGRE / Ogre-Next: C++; MIT; veteran graphics engine with all game logic stripped out, focused on scene-graph management; Ogre-Next upgrades to data-oriented, cache-friendly node scheduling and the HLMS material system; industrial design viewports, medical imaging visualisation, embedded simulation.
- OpenSceneGraph (OSG): C++; OSGPL (LGPL-like); classic hierarchical scene graph, massive PagedLOD (streamed terrain tiles) and spatial culling; military simulation situational systems, GIS, flight-simulator visuals.
- VulkanSceneGraph (VSG): C++; MIT; started by the original OSG author, designed for the Vulkan API, lock-free multithreaded recording, modern memory pools and lightweight DAG nodes; next-generation GIS, remote sensing, industrial CAE pre/post-processing.
- Diligent Engine: C++; Apache-2.0; modern high-level graphics framework plus low-level abstraction across DX11/12, Vulkan, Metal and WebGPU, with shader reflection and render-pass management; the "graphics middle layer" of in-house engines, custom CAD rendering pipelines.
- The Forge (Confetti Interactive): C/C++; Apache-2.0 for the public repo, console platforms need a separate licence; low-level RHI and GPU scheduling framework, not a full game engine; wraps DX12, Vulkan and Metal with memory management, async resource loading, pipeline-state cache and the FSL toolchain; supports GPU-driven rendering.
- NVIDIA Falcor: C++; BSD-3-Clause; NVIDIA's official real-time graphics research engine with a modern FrameGraph and the Slang shader compiler, focused on real-time hardware ray tracing; academic and industry real-time lighting paper reproduction, ray-tracing algorithm experiments.
- Three.js / Babylon.js: JS/TS; MIT / Apache-2.0; the dominant web engines, providing scene-graph hierarchy, camera control, mesh batching and culling, and WebGL/WebGPU abstraction; web 3D showrooms, metaverse web interaction, data-visualisation dashboards.

## Infographic 4: open-source rendering engines

Group 1, real-time PBR / hybrid renderers (approximate the radiative transfer equation within a 16ms/33ms window):
- Filament (Google): C++; Apache-2.0; benchmark industrial real-time PBR renderer for mobile, Cook-Torrance/Disney BRDF, precise IBL integration sampling and Clustered Forward rendering; Android AR/VR, high-fidelity mobile 3D product display.
- Intel OSPRay: C++; Apache-2.0; CPU/GPU hybrid interactive ray-tracing engine built on Intel Embree, focused on large-scale volume rendering; meteorology visualisation, very large CAE meshes.

Group 2, offline production Monte Carlo renderers (path tracing / BDPT / MLT, unbiased or consistent solutions of the Kajiya rendering equation):
- Blender Cycles: C++/CUDA/HIP/OptiX; Apache-2.0; the most successful open-source commercial offline renderer, multiple importance sampling (MIS), wavefront execution and an OSL interpreter; film and animation assets, commercial renders, industrial design.
- MoonRay (DreamWorks): C++; Apache-2.0; Hollywood top-tier MCRT production renderer, deeply vectorised pipeline (AVX-512) and distributed cluster rendering (Arras); feature animation, heavy character and fur rendering.
- LuxCoreRender: C++/OpenCL; Apache-2.0; physically accurate, bidirectional path tracing (BDPT) and photon mapping, strong on caustics and complex refraction; high-end optical simulation, jewellery and glass.
- Appleseed: C++; MIT; modern physically based renderer with Disney BSDF and adaptive sampling; independent animation and CG.
- Radeon ProRender (AMD): C++; Apache-2.0; cross-platform heterogeneous renderer compatible with OpenCL, Vulkan and Metal, using hardware ray tracing; industrial-design viewports, Blender/Maya renders.

Group 3, academic and differentiable renderers:
- PBRT (v4): C++; BSD-2-Clause; the reference implementation of physically based rendering, full-spectrum rendering and GPU-driven wavefront architecture; graphics research, optics textbooks, rendering algorithm benchmarks.
- Mitsuba 3: C++/Python; BSD-3-Clause; fully differentiable research renderer that computes gradients of optical parameters with respect to images; inverse rendering, recovering 3D geometry from 2D photos, AI plus physics optics research.

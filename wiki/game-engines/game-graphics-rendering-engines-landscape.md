# Game vs graphics vs rendering engines: an open-source landscape

> Sources: 工业进化论 (WeChat), "全球开源游戏->图形->渲染引擎全景", 2026-11-04
> Raw: [2026-11-04-open-source-game-graphics-rendering-engines-landscape](../../raw/game-engines/2026-11-04-open-source-game-graphics-rendering-engines-landscape.md)
> Updated: 2026-12-22

## Overview

"Game engine", "graphics engine" and "rendering engine" are often used as synonyms. An infographic series from 工业进化论 argues they are **nested layers with separate jobs**:

**game engine ⊃ graphics engine ⊃ rendering engine**

| | Game engine | Graphics engine | Rendering engine |
|---|---|---|---|
| Question it answers | how to make an interactive game | how to organise a 3D scene and feed the GPU efficiently | how to turn light data into final pixels |
| Contains | gameplay, physics, animation, audio, AI/NavMesh, networking, editor, asset pipeline, GUI | scene graph and spatial trees (Octree/BVH), culling, geometry streaming, Frame Graph, RHI over Vulkan/DX12/Metal | rendering equation, PBR/BRDF/BSDF materials, raster and ray tracing (ReSTIR), shadows (PCSS/VSM), post, denoise, upscale (TAA/NRD/DLSS/ACES) |
| Who thinks this way | game and level designers, client programmers | engine architects, systems graphics programmers | algorithm scientists, shader experts, optics researchers |
| Input | player input, scripts, game state | camera matrices, transforms, bounding boxes | lights, triangles, material parameters, light paths |
| Output | a playable app | a sorted GPU command stream and frame DAG | a 2D colour buffer |
| Non-visual modules | yes | none | none at all |
| Offline use | very little | little | very wide (film, industrial design, science) |

Licence labels below are the post's own and were not re-checked project by project.

## Game engines

| Engine | Language | Licence | Position | Fits |
|---|---|---|---|---|
| Unreal Engine | C++ | source-available, commercial EULA | industry standard: Nanite/Lumen, Chaos, Mass, Blueprints | AAA, virtual production, digital twins |
| Open 3D Engine (O3DE) | C++ | Apache-2.0 | from Amazon Lumberyard (CryEngine roots), Gem modules, Atom renderer | AAA/AA, open worlds, simulation |
| [Godot](../ai-game-creation/godogen.md) | C++/GDScript/C# | MIT | node-and-scene tree, separate 2D and 3D pipelines | indie, light 3D, polished 2D |
| Flax | C++/C# | MIT | Unity-like, C# hot reload, GI and ray tracing | small commercial teams |
| Bevy | Rust | MIT/Apache-2.0 | pure ECS, data-driven, WGPU renderer | data-driven indies, sandbox games |
| [Cocos](cocos-engine.md) | C++/TypeScript | MIT | tiny packages, fast startup, all-platform | WeChat mini games, mobile casual |
| Stride (ex-Xenko) | C# | MIT | pure .NET 3D engine, Roslyn script compilation | C#/.NET shops |
| Wicked Engine | C++ | MIT | one-person DX12/Vulkan engine with software and hardware ray tracing | learning graphics, performance prototypes |

## Graphics engines (scene graph, pipeline, RHI)

| Engine | Language | Licence | Fits |
|---|---|---|---|
| OGRE / Ogre-Next | C++ | MIT | CAD viewports, medical imaging, embedded simulation |
| OpenSceneGraph | C++ | OSGPL (LGPL-like) | military simulation, GIS, flight-simulator visuals |
| VulkanSceneGraph | C++ | MIT | next-generation GIS and CAE, built for Vulkan by OSG's original author |
| Diligent Engine | C++ | Apache-2.0 | RHI layer under in-house engines and CAD (DX11/12, Vulkan, Metal, WebGPU) |
| The Forge | C/C++ | Apache-2.0 (consoles need a separate licence) | low-level RHI and GPU-driven rendering, not a full engine |
| NVIDIA Falcor | C++ | BSD-3-Clause | ray-tracing research with FrameGraph and Slang |
| Three.js / Babylon.js | JS/TS | MIT / Apache-2.0 | web 3D showrooms, data visualisation |

## Rendering engines

- **Real-time PBR or hybrid**, working in a 16ms/33ms frame budget:
  - Filament (Google, Apache-2.0): the mobile PBR reference.
  - Intel OSPRay (Apache-2.0): ray tracing on Embree for big volumes and CAE meshes.
- **Offline production path tracers:**
  - Blender Cycles: Apache-2.0, multiple importance sampling (MIS), OSL.
  - MoonRay (DreamWorks): Apache-2.0, AVX-512 vectorised, distributed through Arras.
  - LuxCoreRender: Apache-2.0, bidirectional path tracing (BDPT) and photon mapping for caustics, jewellery and glass.
  - Appleseed: MIT, Disney BSDF.
  - Radeon ProRender (AMD): Apache-2.0, cross-vendor hardware ray tracing.
- **Research and differentiable renderers:**
  - PBRT v4 (BSD-2-Clause): the textbook reference.
  - Mitsuba 3 (BSD-3-Clause): fully differentiable, used for inverse rendering, for example recovering 3D geometry from photos.

## Why it matters for AI game creation

- **Pick the layer the agent should drive.**
  - Agent tools for whole games target the game engine layer, as [Godogen](../ai-game-creation/godogen.md) and Unity/Unreal skill packs do.
  - Web-game agents mostly drive a **graphics** engine (Three.js) and write the game layer themselves. That is why the [Three.js game skills](../ai-game-creation/threejs-game-skills.md) and [xianmen spell-effects](threejs-skill-vfx-xianmen.md) work keeps rebuilding physics, audio and UI.
- **Agent 3D engines are rendering-plus-modelling engines.** [Bob](../ai-3d-and-motion/bob.md) and [Sculta](../ai-3d-and-motion/sculta.md) model geometry and path-trace it offline, with no game loop. They sit in the bottom box of this diagram.
- **Licence sorts the shortlist.** Every game engine in the post is MIT or Apache except Unreal, which is source-available under a commercial EULA.

## See Also

- [Cocos Engine](cocos-engine.md)
- [Three.js skill VFX in xianmen](threejs-skill-vfx-xianmen.md)
- [Bob](../ai-3d-and-motion/bob.md)
- [Open-source games list](../open-source-games/open-source-games-list.md)
- [Eteru-ThreeJS-VFX](eteru-threejs-vfx.md): effects built on Three.js, exported to Bevy, Godot, Unity and Unreal

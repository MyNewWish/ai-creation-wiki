# AI 3D and motion tools compared

> Sources: GitHub READMEs and repository metadata of the eight repos below, collected 2026-12-10; 智猩猩AI on 3AGameFactory-Motion, 2026-12-05; JDhruv14 line-art-animation README and skill, collected 2026-12-12; wrong-nebula sculta README, collected 2026-12-13; IoT物联网技术 on teardown, 2026-11-28; Any技术 on 3D Model Anything, 2026-11-17; embodied智能的最后一块拼图 on LiteReality-Agent, 2026-11-15; 晚风逐云开 on Code Any Shape, 2026-12-16; xikhar papercraft README, collected 2026-12-17; 旧光与新知 on Papercraft, 2026-12-04; scenario-labs blender-plugin README, collected 2026-12-19; 开源星探 on Scenario for Blender, 2026-12-02; Sandflow-ai sand3d README, collected 2026-12-19; 一页科学课 on sand3d, 2026-11-10; microsoft TRELLIS.2 README, collected 2026-12-21; 极客精研社 on TRELLIS.2, 2026-11-26; google GNM README and package docs, collected 2026-12-21; GH开源捕手 on GNM, 2026-12-20
> Raw: [blender-skills-readme](../../raw/ai-3d-and-motion/blender-skills-readme.md); [motion2mixamorig-readme](../../raw/ai-3d-and-motion/motion2mixamorig-readme.md); [image-blaster-readme](../../raw/ai-3d-and-motion/image-blaster-readme.md); [kimodo-readme](../../raw/ai-3d-and-motion/kimodo-readme.md); [img2threejs-readme](../../raw/ai-3d-and-motion/img2threejs-readme.md); [image-to-3dlab-readme](../../raw/ai-3d-and-motion/image-to-3dlab-readme.md); [motionbricks-readme](../../raw/ai-3d-and-motion/motionbricks-readme.md); [scail-2-readme](../../raw/ai-3d-and-motion/scail-2-readme.md); [2026-12-05-3agamefactory-motion-agentic-rigging-and-motion](../../raw/ai-3d-and-motion/2026-12-05-3agamefactory-motion-agentic-rigging-and-motion.md); [line-art-animation-readme](../../raw/ai-3d-and-motion/line-art-animation-readme.md); [sculta-readme](../../raw/ai-3d-and-motion/sculta-readme.md); [2026-11-28-teardown-threejs-3d-teardown-simulator-skill](../../raw/ai-3d-and-motion/2026-11-28-teardown-threejs-3d-teardown-simulator-skill.md); [2026-11-17-wes-bos-3d-model-anything-iphone-scan-to-threejs](../../raw/ai-3d-and-motion/2026-11-17-wes-bos-3d-model-anything-iphone-scan-to-threejs.md); [2026-11-15-litereality-agent-room-scan-to-interactive-simulation](../../raw/ai-3d-and-motion/2026-11-15-litereality-agent-room-scan-to-interactive-simulation.md); [2026-12-16-code-any-shape-image-to-editable-blender-3d-code](../../raw/ai-3d-and-motion/2026-12-16-code-any-shape-image-to-editable-blender-3d-code.md); [papercraft-readme](../../raw/ai-3d-and-motion/papercraft-readme.md); [2026-12-04-papercraft-skill-3d-paper-game-worlds](../../raw/ai-3d-and-motion/2026-12-04-papercraft-skill-3d-paper-game-worlds.md); [scenario-blender-plugin-readme](../../raw/ai-3d-and-motion/scenario-blender-plugin-readme.md); [2026-12-02-scenario-blender-plugin-ai-studio-in-blender](../../raw/ai-3d-and-motion/2026-12-02-scenario-blender-plugin-ai-studio-in-blender.md); [sand3d-readme](../../raw/ai-3d-and-motion/sand3d-readme.md); [2026-11-10-sand3d-100k-3d-models-as-code](../../raw/ai-3d-and-motion/2026-11-10-sand3d-100k-3d-models-as-code.md); [trellis-2-readme](../../raw/ai-3d-and-motion/trellis-2-readme.md); [2026-11-26-trellis-2-3-second-pbr-3d-with-training-code](../../raw/ai-3d-and-motion/2026-11-26-trellis-2-3-second-pbr-3d-with-training-code.md); [gnm-readme](../../raw/ai-3d-and-motion/gnm-readme.md); [2026-12-20-google-gnm-3d-head-model-teeth-and-tongue](../../raw/ai-3d-and-motion/2026-12-20-google-gnm-3d-head-model-teeth-and-tongue.md)
> Updated: 2026-12-21

## Overview

These tools make 3D assets and character motion, mostly to feed games and video. They split into four groups:
- **Agent skills or workflows** that drive other tools: Blender Skills, image-blaster, img2threejs, teardown (interactive machine teardown simulators), 3D Model Anything (iPhone LiDAR room scan → Three.js scene, with its own capture app), line-art-animation (2D SVG line art rather than 3D), and Papercraft (pop-up paper worlds in three.js or Canvas 2D, rendered to MP4).
- **Local apps or pipelines:** AssetFurnace, Motion2MixamoRig.
- **Engines for agents:** Sculta, a small Rust modeling engine that replaces headless Blender scripting, and sand3d, a Python library over `bpy` that writes objects as short programs with named parts and joints.
- **Research models and systems:** Kimodo, MotionBricks, SCAIL-2, TRELLIS.2 (image → PBR mesh), GNM (3D head model and face capture), LiteReality-Agent (RGB-D room scan → editable, MuJoCo-ready scene), and Code Any Shape (image or mesh → editable Blender code from a 4B model).

A ninth entry, 3AGameFactory-Motion, comes from a WeChat article rather than a README, so it has no star count here.

## Comparison

| Tool | Does | Form | Runs on | Licence | Stars |
|---|---|---|---|---|---|
| [img2threejs](img2threejs.md) | image → procedural Three.js or textured GLB | agent workflow | host agent (+ paid Tripo for textured) | Apache-2.0 | 22971 |
| [image-blaster](image-blaster.md) | image → splat world + meshes + SFX | Claude Code skills | World Labs + FAL APIs | MIT | 13075 |
| [Blender Skills](blender-skills.md) | Blender modeling to engine export | skill pack via Blender MCP | local Blender | MIT | 6668 |
| [GNM](gnm.md) | parametric 3D head (253 identity + 383 expression, teeth, tongue, eyes) + photo/monocular video fitting → OpenXR 68 blendshapes | model library + perception suite | Python 3.12+, CPU (LLVM) or NVIDIA; edge landmark preset | Apache-2.0 (code and weights) | 3,071 (per article) |
| [Kimodo](kimodo.md) | text/constraint → human or robot motion | diffusion model + demo | NVIDIA GPU | Apache-2.0 code; NVIDIA model licences | 4583 |
| [Motion2MixamoRig](motion2mixamorig.md) | video → Mixamo character motion | CLI + Blender extension | local | Apache-2.0 | 2279 |
| [MotionBricks](motionbricks.md) | real-time pose in-betweening | model + runtime | NVIDIA GPU (TensorRT) | Apache 2.0 code; NVIDIA model licences | 1873 |
| [AssetFurnace](assetfurnace.md) | sentence/picture → rigged, animated GLB | local web studio | Apple Silicon or NVIDIA | Apache-2.0 | 1411 |
| [3AGameFactory-Motion](3agamefactory-motion.md) | sentence → rigging + controlled motion for any body type | agentic framework (LLM + kinematic executor) | host LLM | not stated in source | — |
| [line-art-animation](line-art-animation.md) | brief or reference clip → animated 2D line-art SVG component, optional video | Claude skill/plugin + TypeScript library + MCP | local (Node, browser; Chrome + FFmpeg for video) | MIT | not collected |
| [Sculta](sculta.md) | Sculta-Pipe script → watertight mesh, renders, GLB/STEP/3MF | CLI + WASM + MCP server (pure Rust) | anywhere, no GPU (~1.7 MB native, ~0.8 MB WASM) | GPL-3.0-or-later | not collected |
| [sand3d](sand3d.md) | short Python program → named-part, jointed model; GLB/URDF/USDA/IFC/OBJ/STL | Python library over Blender `bpy` + six HF program datasets | local Python 3.13 or 3.11 with bpy | Apache-2.0 (datasets CC BY 4.0) | not collected |
| [teardown](teardown.md) | sentence → interactive 3D machine teardown simulator (single offline HTML), optional 60fps MP4 | agent skill + runtime toolkit | browser (three.js); Node.js, Playwright, FFmpeg, Python to build | MIT | not collected |
| [Scenario for Blender](scenario-blender-plugin.md) | image, video, mesh, PBR, audio, HDRI and greybox Blockout generated inside Blender; local MCP for agents | Blender 5.0+ extension (experimental) | Scenario cloud API, paid Creative Units | GPL-3.0-or-later (skills MIT) | not collected |
| [Papercraft](papercraft.md) | brief or references → walkable pop-up paper world, web page or MP4 | agent skill + JS kit + capture scripts | browser; Playwright + ffmpeg for MP4 | MIT | not collected |
| [3D Model Anything](3d-model-anything.md) | LiDAR iPhone room scan → editable Three.js scene, checked against posed photos | iPhone capture app + agent skill + Three.js viewer | iPhone/iPad with LiDAR (iOS 17+); host agent; Node.js 22.12+ viewer | MIT code and skill; separate ASSETS-LICENSE for demo assets | 2,621 (per article) |
| [LiteReality-Agent](litereality-agent.md) | RGB-D room scan → editable `Room.py` scene with articulated objects, exported to MuJoCo | research agentic system (paper) | host coding agent + TRELLIS.2; scan from LiteReality Scan | not stated in source | — |
| [Code Any Shape](code-any-shape.md) | image or mesh → short parametric GeoFunc script, built into GLB by Blender | 4B vision-language model + `cas` CLI + Hugging Face demo | Linux + 16GB NVIDIA GPU locally; Blender 5.0.1 exactly | Apache-2.0 code and weights; optional extra GPL-2.0-or-later | not collected |
| [TRELLIS.2](trellis-2.md) | image → PBR-textured GLB (base colour, roughness, metallic, opacity); texturing for existing meshes; training code | 4B generative model (O-Voxel + sparse VAE + DiT) | Linux, NVIDIA ≥24GB (A100/H100 verified); ~3 s at 512³ on H100 | MIT (nvdiffrast/nvdiffrec separate) | not collected |
| [SCAIL-2](scail-2.md) | character animation/replacement in video | video model | GPU; ComfyUI | Apache-2.0 | 1353 |

## Patterns

- **Model weights carry separate licences.** NVIDIA's model licences differ from their code licences, and AssetFurnace records the licence of every asset it produces.
- **Two shared bodies.** Kimodo and MotionBricks both target the SOMA body and the Unitree G1 robot.
- **LLM-written motion programs versus motion models.** 3AGameFactory-Motion reports that an LLM writing a motion program beats both a dedicated motion model and video recovery on numeric control. It scored 47.03 against 7.36 and 11.00. Kimodo and MotionBricks belong to the dedicated-model route.
- **Blender as backend, or a replacement for it.** Blender Skills drives a live Blender through MCP. Sculta replaces headless Blender `bpy` scripts with its own declarative language. Its README reports 3.49× fewer completion tokens and a higher pass rate than `bpy`. sand3d keeps `bpy` underneath but wraps it in a short named-part vocabulary; its README reports a median 4.0× fewer tokens than Blender Python on 30 parts.
- **Code-built 3D without a modeller.** img2threejs (procedural path), Sculta, teardown and Code Any Shape all build geometry from code rather than generative meshes. Code Any Shape trains a dedicated 4B model to write its 86-function GeoFunc language in a single pass, rather than having a general agent loop render → fix. Its authors report 80.7% generation success against 47.5% for the best closed-source model writing Blender Python. teardown aims at teaching demos and says it is not CAD, whereas Sculta exports STEP.
- **Capture real spaces instead of generating them.** 3D Model Anything starts from LiDAR scans and posed photos of a real room. Its agent compares renders with the original photos from the same camera poses, unlike img2threejs, which works from a single reference image. LiteReality-Agent, a Cambridge research system, runs the same loop on RGB-D scans and adds layout repair, collision and support checks and MuJoCo export. On its 10 scenes it beat GPT-6 and Fable 5.1 coding agents given the same scan.
- **Feeding game pipelines.** Godogen, Three.js Game Skills and Universal Modder all generate 3D through similar services: Tripo, FAL and Blender.

## See Also

- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [AI video creation tools compared](../ai-video-creation/ai-video-creation-tools-compared.md)
- [Astra 3D Studio and a 20-repo open 3D studio stack](astra-3d-studio-and-20-tool-stack.md)
- [TRELLIS.2](trellis-2.md)
- [GNM](gnm.md)

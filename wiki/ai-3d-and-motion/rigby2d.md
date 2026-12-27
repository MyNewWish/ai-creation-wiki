# Rigby2D: open-source 2D skeletal animation editor (a Spine alternative) with AutoRig, film rendering and nine runtimes

> Sources: jaisurya-dev-art, Rigby2D GitHub README and repository metadata, collected 2026-12-24; AI 趣玩日记 (WeChat), "rigby2d开源动画编辑器", 2026-12-24
> Raw: [rigby2d-readme](../../raw/ai-3d-and-motion/rigby2d-readme.md); [2026-12-24-rigby2d-open-source-spine-alternative](../../raw/ai-3d-and-motion/2026-12-24-rigby2d-open-source-spine-alternative.md)
> Updated: 2026-12-27

## Overview

Rigby2D (jaisurya-dev-art/rigby2d) is a **full 2D skeletal animation editor for games and film**, dual-licensed **MIT / Apache-2.0**. It runs in the browser at rigby2d.com/editor or as signed, auto-updating desktop apps for Windows, macOS and Linux.

The WeChat post frames it as the third option for 2D bone animation. Spine is a paid subscription with a closed core, and DragonBones has not been updated in years. AlternativeTo lists Rigby2D next to Spine, DragonBones and Live2D.

**Status at collection:** 692 stars (the post said 671), created 2026-10-13, last push 2026-12-23. One developer builds it around a day job. Its logo and demo characters are proprietary; the code is open.

## What it does

- **AutoRig.** A layered PSD, SVG or Aseprite file becomes an **editable rig in one step**, with bones, joints, bending meshes and IK.
- **A full rigging toolset:**
  - weighted meshes with locked points and holes, linked meshes, skins, events and clipping;
  - IK, transform, path, physics and slider constraints that "never jump";
  - **2.5D turn and warp deformers**: one handle turns and tilts a head in depth, and every runtime plays it.
- **Animation:** a dopesheet, a graph editor with Bézier handles, onion skinning, a pose library, face controls and **retargeting between characters**.
- **Film workspace:**
  - 4K, timecode, an animatable camera and audio tracks;
  - effects: glow, blur, depth of field, motion blur and colour grading;
  - GPU rendering to PNG sequences, **WebM with alpha** and MP4.

  Every shot of the 0.6 trailer was made in Rigby2D.
- **Scenes:** several characters on one stage, with NLE-style clips and parallax layers, playable in games through the runtimes.
- **Shipping to games:**
  - lossless skeleton JSON (3.8, 4.2, 4.3) and binary `.skel` with atlases;
  - **nine runtimes**, each checked frame by frame against the editor: JavaScript, Phaser, PixiJS, Rust, C++ (Defold), Unity, Godot, Cocos Creator and Python (Ren'Py);
  - sprite-sheet export for frame-based engines.
- **Migration:** it opens **Spine exports** (with a migration checker), DragonBones projects and Aseprite files, where Aseprite tags become animations.
- **Automation:** Python scripting, sandboxed Python add-ons, and a `rigby` command line that converts, validates, exports, runs AutoRig and renders on the GPU from scripts or CI.

## By hand or with AI

The README's stance is unusual for 2026 and spelled out in a table:
- No feature needs AI, and everything works offline.
- Nothing ships or downloads a generative model, nothing uploads your art, and nothing trains on it.
- AI-generated art is **not accepted** in its "Made with Rigby2D" showcase.

**AI is optional.** A separate MCP server, installed as `Rigby2D-AI.mcpb` in Claude Desktop, lets an assistant you choose rig, animate and handle repetitive work. It can touch only the folders you allow, the same reach as the CLI and Python scripting. A `skills/rigby2d` skill teaches an assistant the `.rigby` format even without the server. An upcoming release will let the assistant draw art as SVG.

Two small recognition models run locally and only on request:
- **Whisper** turns your own recording into words with timings for viseme lip-sync;
- **MediaPipe Pose** turns a video you filmed into ordinary, editable keys.

## Where it fits

- **[LangCore Live2D Studio](langcore-live2d-studio.md)** uses AI to split one anime sheet into 47 layers for Live2D-style motion. Rigby2D is the hand-or-agent editor that rigs and ships layered art to game engines. Both pages cover 2.5D head turns, by different routes.
- **[Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md)** shares the layered idea, but only with camera moves and no rig.
- For **AI-built 2D games**, the nine runtimes and the CLI make Rigby2D a plausible animation back end: an agent can AutoRig, export and validate through the CLI or MCP while a person keeps the art.

## See Also

- [LangCore Live2D Studio](langcore-live2d-studio.md)
- [Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Humanoit](humanoit.md): the 3D counterpart, a browser character editor with an MCP server
- [Spine AI Generator](spine-ai-generator.md): one illustration → split parts, inpainted occlusions, bones and weights → Spine assets
- [Mesh Avatar Studio](mesh-avatar-studio.md): one illustration → agent-rigged 2D mesh avatar you stream as through OBS
- [Live2D Forge](live2d-forge.md): single anime illustration → 49 layers, 21-bone rig, relightable K2D2 avatar on pure WebGPU (MIT)
- [nb3-pixel-character-craft](../ai-game-creation/nb3-pixel-character-craft.md): Nano Banana 3 skill for pixel sprite sheets on CC0 IK mannequins
- [Agent Sprite Forge](agent-sprite-forge.md): agent skills for full 2D move sets, maps and single-HTML playable games from one request

# blender-anything (TiElixir): rebuild a real room in Blender from a phone video

> Sources: TiElixir and contributors, blender-anything GitHub README and skill references, collected 2026-12-22; 王二AI (WeChat), "手机拍个房间的视频，Blender Anything 就能帮你 1:1 复刻。", 2026-12-21
> Raw: [blender-anything-readme](../../raw/ai-3d-and-motion/blender-anything-readme.md); [2026-12-21-blender-anything-phone-video-to-room](../../raw/ai-3d-and-motion/2026-12-21-blender-anything-phone-video-to-room.md)
> Updated: 2026-12-26

## Overview

blender-anything (TiElixir/blender-anything, MIT) is an **agent skill plus local Python scripts**. It turns a phone video of a real place into an **editable Blender scene at real size**. At collection it had 1934 stars and was created 2026-12-16; the WeChat article counted 1600+ in under five days.

Its slogan is "measures first and labels its guesses". Unlike single-image-to-3D generators, the agent:

1. solves where the camera was;
2. measures the walls, floor and objects;
3. builds ordinary geometry and matches the phone's light;
4. hands back **an evidence list** marking every object as measured, estimated or guessed, with an error in centimetres where one exists.

The README's showcase is a 33-second clip of a room with a hanging egg chair. Every piece of furniture comes out as a selectable, movable, re-lightable model.

## What to give it

| Input | | Purpose |
|---|---|---|
| Phone video | required | camera path, shapes, colours, light |
| One known size | recommended | scale (a 60 cm tile, a brick, a two-metre door); without it, sizes are only relative |
| **Robot vacuum floor-plan screenshot** | optional | a check on the room outline, wall angles and scale |
| Phone LiDAR scan or RealityScan model | optional | real size, a shape check, or (RealityScan) the cameras themselves |

**The vacuum trick.** In the showcase room, the solve found one wall slanted by about 19°, and the vacuum's map showed about 18°. The map's 5 cm grid agreed with the tile scale to within about 5%. The article reports this as an error of no more than 5%.

The README calls the map **a check, not the plan**: furniture against a wall looks like wall, and the map knows nothing about heights.

**Accuracy of scans**, per the README, against a survey laser scanner on public data:

- iPad LiDAR was 2.2 cm out on a typical wall-to-wall distance.
- RealityScan was 1.3 cm out in the one scene tried.

## How it works

The pipeline is **look → mark → solve → build → match light → compare**, repeated.

- **Look.**
  - ffmpeg extracts frames, rounded so frames aren't pulled about 0.1 s late.
  - The script reads the capture time and tells the agent to convert UTC to local time before guessing the light source. A clip shot after 4 a.m. is not sunlit, however bright it looks.
- **Mark.**
  - The agent reads pixel positions of corners, screws and tile joints from sharp, overlapping frames.
  - The frames carry a 100-px grid with coordinates, and zoomed insets with a ruler for small anchors.
- **Solve.**
  - A NumPy-only solver fits every camera (position, focal length, lens) together with the walls and floor in one optimisation, and reports standard errors.
  - Small unmarked objects are found by triangulating sight lines from several frames.
- **Build.** A Blender kit script makes surfaces, objects, cloth, cushions, fur, lights and the camera path. It runs Blender headless, with **no Blender MCP needed** and no effect on any file you have open.
- **Match light.**
  1. A script fits the phone's exposure and lens glow, spreading bright areas at several blur sizes over 12 iterations.
  2. The white ceiling sets the light colour.
  3. Big walls are colour-corrected, **two thirds of the suggested change at a time**, because walls light each other.
- **Compare.** Side-by-side sheets of frame and render drive the next round of fixes.

**Craft details** in the references:

- LED strips emit in one direction only.
- Cushions use cloth inflation at a pressure of about 1.2. Above about 3, the corners pinch into star points.

**Respecting your edits.** If you edit the `.blend` yourself, a snapshot script compares object positions, meshes and materials before the agent overwrites it, and keeps your changes.

## How well it works

| | night room (sample) | courtyard (sample) |
|---|---|---|
| cameras solved | 24 of 24 | 24 of 24 |
| typical position error | 0.8 cm | 1.6 cm |
| focal length | 636 px (true 640) | 642 px (true 640) |
| exposure | within 0.2 stops | within 0.01 stops |

The samples are synthetic, so their true sizes are known, and the marks are scripted. On the real 33-second showcase clip, 32 of 38 frames solved from rough guesses. That room also had several rounds of manual corrections for the demo.

- **Good at:** rooms, shops, facades, streets, courtyards, furniture and boxy objects.
- **Bad at:** trees, terrain, water, crowds, mirrors and glass walls. Use photogrammetry or Gaussian splatting for those.
- **It is not one-click.** A detailed room can take **an hour or more** of the agent marking, reading error reports and iterating.
- It was tested only with **Claude Code and Claude Opus 5.5**, though any agent that reads `SKILL.md` folders can load it.
- The scripts run locally, but the agent's model provider sees the frames it looks at.

## Setup

1. Install Blender 5, ffmpeg and Python 3.10+.
2. In Claude Code, run `/plugin marketplace add TiElixir/blender-anything`, then `/plugin install blender-anything@blender-anything`.
3. The agent installs its packages into a project `.venv`.

## Compared with

- **[3D Model Anything](3d-model-anything.md)** turns an iPhone LiDAR room scan into a Three.js scene. blender-anything starts from ordinary video and outputs Blender, using LiDAR only as an optional check.
- **[LiteReality-Agent](litereality-agent.md)** turns an RGB-D scan into a simulation-ready scene. It is research-grade, with different inputs.
- **[Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md)** is another agent-drives-Blender case. That one is art-directed from a poster; this one is measured from footage.

## See Also

- [3D Model Anything](3d-model-anything.md)
- [LiteReality-Agent](litereality-agent.md)
- [Blender Skills](blender-skills.md)
- [Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [OOOSplat](ooosplat.md): local one-click video/photos → Gaussian splats (COLMAP + Brush), with an MCP server for agents
- [MCP for Blender](mcp-for-blender.md): the community agent-to-Blender bridge (formerly blender-mcp, GPL-3.0 from v2.4.0) with visual self-checks
- [Open-source Skydive alternatives](../ai-coding-agents/skydive-open-source-alternatives.md): the 逛逛GitHub roundup that also featured Blender Anything
- [LEGO-Anything (UMD + AWS)](lego-anything.md): research benchmark for agent Blender reconstruction from one photo; scoped edits with rollback

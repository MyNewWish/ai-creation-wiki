# OOOSplat: local desktop app that turns videos and photos into 3D Gaussian Splats in one click (with MCP for agents)

> Sources: ooolabdev, OOOSplat GitHub README (English) and repository metadata, collected 2026-12-24
> Raw: [ooosplat-readme](../../raw/ai-3d-and-motion/ooosplat-readme.md)
> Updated: 2026-12-24

## Overview

OOOSplat (ooolabdev/ooosplat, **Apache-2.0**, Rust and Tauri) is a desktop app that wraps the usual 3D Gaussian Splatting toolchain behind one button. You pick videos (ordinary or 360° panorama) or image folders, a project folder and a quality preset. It then runs four steps:
1. frame preparation with FFmpeg;
2. camera reconstruction with **COLMAP**;
3. splat training with **Brush**;
4. validating and publishing `final.ply`.

After that you preview, clean up and export the result. **Everything runs on your own CPU and GPU**, and FFmpeg, COLMAP and Brush come bundled.

**Status at collection:** 2969 stars, created 2026-08-15, last push 2026-12-23, README describing the 0.9.2 development build.
- **Windows 11 x64** is the main platform.
- **macOS 15+ on Apple Silicon** is an unsigned Alpha, where COLMAP always runs on the CPU.
- **Ubuntu 24.04 x86_64** is an Alpha `.deb`.

**For agents:** an optional **MCP server**, turned on under Settings → MCP, lets local agents such as Codex do everything the UI does without simulating clicks:
- inspect inputs;
- collect the user's answers;
- start or resume tasks;
- read status and logs;
- export saved edits as PLY, compressed PLY, SPZ or SOG.

There is also a `splatstudio` CLI with `health`, `probe`, `plan`, `extract` and `generate` commands.

## Pipeline

```mermaid
flowchart LR
    IN["Videos (MP4/MOV, 360° ERP)<br/>or image folders"] --> FF["FFmpeg/FFprobe<br/>sample frames per preset,<br/>RGBA + masks if transparent"]
    FF --> CM["COLMAP 4.2.1<br/>features (CUDA or CPU),<br/>sequential / exhaustive matching,<br/>bridge-frame recovery"]
    CM --> MG["MoGe-2 depth + normals<br/>(optional Beta)"]
    CM --> BR["Brush (OOOBrush)<br/>train splats on chosen GPU,<br/>low-memory mode, one OOM retry"]
    MG --> BR
    BR --> PLY["validate → final.ply"]
    PLY --> ED["Preview + edit<br/>(WebGPU/WebGL2)"]
    ED --> EX["PLY · compressed PLY · SPZ v4 · SOG<br/>MP4 (1080×1920 / 1920×1080) · offline HTML"]
```

## Quality presets

| Preset | Video frames kept | COLMAP long edge / features | Brush training |
|---|---|---|---|
| Fast | 6 FPS | 1,200 / 4,096 | 8,000 iterations, long edge up to 1,600 |
| Balanced | 8 FPS | 1,600 / 8,192 | 15,000 iterations, long edge up to 1,920 |
| Detailed | 12 FPS | 3,200 / 16,384 | 30,000 iterations at source resolution |

- **Splat budgets scale with the input.** The budget is computed from the training views' effective pixels and mean track length, with coefficients 0.2, 0.3 and 0.4. Panoramas use 0.6, 0.8 and 1.0.
- **Short videos** keep at least 30 frames.
- **Weak registration triggers a retry.** If under 80% of frames register, one targeted bridge-frame attempt adds up to 20% more frames.
- **Out-of-memory recovery.** After a confirmed GPU out-of-memory error, one automatic retry runs at 80% of the splat count, without lowering resolution.

## What stands out

- **Few settings to learn.** It picks frame sampling, reconstruction and training parameters from your hardware, the input type and the resolution.
- **Mixed inputs:**
  - several videos and image sets reconstructed as one scene;
  - full 360°×180° ERP panoramas, reconstructed jointly with ordinary cameras;
  - transparent MOV and PNG files, plus foreground and background masks;
  - GPS metadata in photos for north orientation and metric scale (validated on Windows x64);
  - import of existing PLY, SOG, SPZ, SPLAT and KSPLAT files.
- **Reshoots.** Add new footage to a finished project to fill in detail. Failed or cancelled tasks resume and reuse valid work.
- **An editor in the preview:**
  - rectangle, sphere and box selection, with non-destructive delete, crop and invert;
  - move and rotate gizmos;
  - WASD fly-through;
  - a **floater-removal strength slider**.
- **Export:** standard or compressed PLY, SPZ v4, single-file SOG, a 23-second 30 FPS orbit MP4 in portrait or landscape, and a standalone offline HTML viewer.
- **Licensing of outputs is spelled out.** Generated models don't inherit Apache, GPL or LGPL terms just because OOOSplat made them. The OOOSplat name and logo are trademarks and are not covered by the licence.

**Privacy note:** anonymous usage statistics are **on by default** and can be turned off under Settings → Privacy. They send a random install ID, the version, stage timings and enumerated error codes, never media, file names, paths or logs. Error reports are sent only when you choose to send one, after previewing it.

**Capture tips from the FAQ:** a low registration rate means COLMAP lacked overlapping views. Shoot an orbit video with stable exposure, sharp frames, continuous motion and plenty of overlap, and avoid fast rotation. Projects keep source copies and intermediates, so expect heavy disk use.

## Where it fits

- **Real capture, not generation.** OOOSplat reconstructs splats from footage you shot. **[image-blaster](image-blaster.md)** instead generates a splat world from *one* image through World Labs, and **[Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md)** fakes depth from one photo, with 3DGS and gsplat as one of its render paths.
- **[blender-anything](blender-anything.md)** and **[LiteReality-Agent](litereality-agent.md)** also start from phone video or scans, but produce *editable meshes and measured rooms*. OOOSplat produces a photoreal splat you view, clean up and export.
- **An agent back end.** Because it has MCP, an agent pipeline can call OOOSplat to turn a captured location into a splat backdrop for a game or video scene.

## See Also

- [image-blaster](image-blaster.md)
- [blender-anything](blender-anything.md)
- [LiteReality-Agent](litereality-agent.md)
- [Photo → 3D parallax Live Photo](photo-to-3d-parallax-live-photo.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)

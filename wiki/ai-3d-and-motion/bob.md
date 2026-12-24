# Bob (Bndrwe): a 1.22 MB 3D modeling and path-tracing engine for agents

> Sources: Bndrwe, bob GitHub README and repository metadata, collected 2026-12-22; GH开源捕手 (WeChat), "1.15MB单文件！3天爆火的开源3D引擎", 2026-12-21; 寅时三刻 (WeChat), "仅1.16MB！开源Bob让AI出3D", 2026-12-24
> Raw: [bob-readme](../../raw/ai-3d-and-motion/bob-readme.md); [2026-12-21-bob-1-15mb-single-file-3d-engine](../../raw/ai-3d-and-motion/2026-12-21-bob-1-15mb-single-file-3d-engine.md); [2026-12-24-bob-1-16mb-ai-3d-benchmarks](../../raw/ai-3d-and-motion/2026-12-24-bob-1-16mb-ai-3d-benchmarks.md)
> Updated: 2026-12-24

## Overview

Bob (Bndrwe/bob, MIT) is a 3D modeling, lighting and rendering engine for AI agents, shipped as **one static binary with no dependencies**. At collection it had 2955 stars and was created 2026-12-18. The first WeChat post counted 2,400+ stars in its first 3 days. A later post counted 3,544 and noted a Product Hunt launch, and GitHub showed 3764 stars on 2026-12-24.

You don't write Bob; your coding agent does:

1. It runs `bob spec` to learn the language. The core fits on one screen, about 1,000 tokens.
2. It writes a short pipe-style script.
3. It reads the checks Bob prints for every part and fixes its own mistakes.
4. It hands you PNG, GIF or video, plus GLB, STL, OBJ or 3MF.

The language follows **Sculta-Pipe**. Sculta scripts that only use operations Bob has run unchanged.

Bob is **written in Rattle**, Anthropic's verified systems language. `bazel build //:bob_proved` proves every operator, index, cast and float operation safe. It is the first sizeable program in the wiki built in [Rattle](../ai-coding-agents/rattle.md).

## The self-check loop

Every part comes back with compact checks:

- closed solid (`WT=ok`), shells and holes (`g=1`);
- volume and bounding box;
- **parts that almost touch without being joined**.

The README's example is a mug. Bob warns that the mug and its handle almost touch but are not joined. The agent joins them and reruns, and gets one solid with one hole (the handle loop).

Other features for agents:

- Errors give the line, the column and the fix.
- `--preview` checks a scene without a full render.
- **Batch runs** take many scripts and `--variant` overrides in one call. Through MCP, 20 variants cost about 70% fewer tokens per model than 20 separate calls.
- There is an MCP server, and the installer saves a Claude Code skill.
- `bob-live` gives a live preview window that also works on a phone over LAN.

## What it can make

- **Modeling:**
  - primitives, revolve, extrude, sweeps, lofts, splines, gears and threads, deforms, 3D text;
  - exact local booleans with a BSP fallback, so a cut that touches a few faces redoes only those faces;
  - bevel, shell, subdivision, mirror and arrays;
  - named hierarchies with joint pivots, so an arm turns at the shoulder.
- **Photoreal rendering:**
  - a CPU path tracer with HDRI and physical skies, rough metals, glass, subsurface scattering, and procedural wood, marble and brick;
  - photo textures, depth of field, and AgX/ACES tone mapping;
  - `photo()`: one line that puts the subject in a room with window light and a lens.
  - Experimental GPU builds (CUDA/OptiX, Metal) handle only a subset of scenes.
- **Animation and characters:**
  - keyframes and motion blur;
  - skeletons for a person, bird or four-legged animal, with automatic skinning;
  - ready-made walk, run, idle, jump, wave and flap motions, with swinging hair and straps;
  - output as an animated GLB with named clips for game engines.
- **Handoff:**
  - GLB carries PBR materials, lights and camera into Blender, three.js, Unity, Unreal or Godot. It has no UVs; a script adds box-projected ones.
  - 3MF and STL go to slicers, with `units("mm")`.
  - A Blender add-on rebuilds Bob's shaders as editable nodes.

## Benchmarks (Bob's own)

The numbers are geometric means over 31 small test parts on a shared 4-core machine. Each run is start, build and save GLB:

| | Bob | Sculta 0.4.8-dev | Blender 4.0.2 |
|---|---|---|---|
| Whole run | 3.82 ms | 6.59 ms (1.7x slower) | 720 ms (189x slower) |
| Peak memory | 1.99 MB | 5.89 MB | 219 MB (110x more) |
| Program size | 1.22 MB | 4.06 MB | 149 MB plus 467 MB of libraries |
| Script size (words and symbols) | 70 | 70 | 719 |

The README warns that the parts are small and quick, so **Blender's startup time dominates its numbers**.

The WeChat post quotes an earlier version of the same test: a 1.15 MB binary, 217.4 times faster and 109.8 times less memory than Blender. The README now says 1.22 MB and 189x on average. Use the README's figures. A third post, published a few days later, gives yet another set: a 1.16 MB file, 3.16 ms average per run, 1.83 MB peak memory, 218 times faster than Blender 4.0.2 on average and up to 409 times, and script tokens down from 719 to 69.7. The binary size and speedup shift with each release, so treat any single figure as approximate.

## Limits

- **What it is for.** The third post sums it up well: Bob suits parametric modeling, structural parts and quick prototypes, including 3D-print parts and product stills. Film-grade character sculpting still needs professional art software.

- **Native on 64-bit Linux only**, because the Rattle compiler only targets x86-64 Linux.
  - macOS and Windows run it through Docker or WSL.
  - On Apple Silicon the installer uses QEMU, because Docker's Rosetta gives wrong results. A native Metal build exists but is experimental.
- Rendering is on the CPU by default.
- Each part has one material.
- The post's framing: good for **parametric parts** (3D-print brackets, product renders), not a replacement for hand sculpting or skeletal animation work.

## See Also

- [Sculta](sculta.md): the GPL Rust engine whose Sculta-Pipe language Bob follows
- [Rattle (Anthropic)](../ai-coding-agents/rattle.md): the verified language Bob is written in
- [Blender Skills](blender-skills.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Game vs graphics vs rendering engines](../game-engines/game-graphics-rendering-engines-landscape.md): open-source landscape incl. Cycles, PBRT, Mitsuba
- [3d-builder](3d-builder.md): production management for Codex in Blender/UE5, the heavier end of agent 3D work

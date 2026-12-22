# Astra 3D Studio and a 20-repo open 3D studio stack

> Sources: 0xCodez, astra-3d-studio GitHub README, collected 2026-12-19; 比特喵资源站 (WeChat), 太牛了！20个开源工具打造自己的3D工作室, 2026-12-19
> Raw: [astra-3d-studio-readme](../../raw/ai-3d-and-motion/astra-3d-studio-readme.md); [2026-12-19-20-open-source-tools-3d-studio](../../raw/ai-3d-and-motion/2026-12-19-20-open-source-tools-3d-studio.md)
> Updated: 2026-12-22

## Overview

A short WeChat list pitches 20 free repositories you can hand to GPT-6.3 Astra (or any coding agent) to set up a 3D studio. Its opening line is a jab at AI video slop. The pipeline it describes runs requirements → modelling → textures → engine → testing → delivery.

The anchor repo is **Astra 3D Studio** (0xCodez/astra-3d-studio). Highwater, a browser game built with the same methods, comes from the same author.

## Astra 3D Studio

"An agent-ready 3D workshop": you brief a scene in one sentence, study its light, materials and physics, then build and render it in Three.js, Blender or Unreal Engine 5.
- **Five worked studies,** each covering one discipline:
  - optics and materials: a field lens in Blender Cycles;
  - light: an opal lamp;
  - physics and sound: a bell, with Web Audio;
  - cloth and motion: silk flags;
  - scene assembly: an Unreal Engine 5 gallery.

  Each study ships final, clay and wireframe passes, so you can judge shape apart from surface.
- **`npm run brief`** copies a scene template into `work/<slug>/` with the original request, a calibration gyroscope and a review checklist. It runs no language model itself; you give the generated BRIEF.md to whichever coding agent you choose. `npm run render` captures proofs.
- **Deterministic Three.js scenes:** `?t=<seconds>` gives the same frame every time, `?pass=final|clay|wire` switches pass, and `window.__frameReady` signals capture. That makes automated frame checks with Playwright possible.
- **Blender and Unreal:**
  - headless `bpy` scripts build the Blender studies and export GLB;
  - an Unreal Python bridge plans a map without the editor, then builds it through an editor commandlet.
- **Requirements:** Node.js 22.12+ or 24+.
- **Licence:** the repo had no LICENSE file at collection, so its reuse terms are unclear. Its README separately lists a larger "50-Tool Stack" with each tool's licence.

## The 20 repos, as the post groups them

| Group | Repos | In this wiki |
|---|---|---|
| Build scenes | Astra 3D Studio, three.js, Vite, Highwater (finished game) | [Three.js Game Skills](../ai-game-creation/threejs-game-skills.md) |
| Direct the AI | Codex CLI, Claude Code, T3 Code, OpenAI's Game Studio plugin, the Playwright skill | [T3 Code](../ai-coding-agents/t3code.md) |
| Modelling and assets | Blender, MPFB2 (realistic humans), Blender MCP, Poly Haven assets, glTF-Transform, meshoptimizer | [Blender Skills](blender-skills.md), [Scenario for Blender](scenario-blender-plugin.md) |
| Engine and testing | Unreal Engine, Unreal MCP, Playwright, SwiftShader (render tests without a GPU), FFmpeg | [Unreal Engine skills for Claude Code](../ai-game-creation/unreal-engine-skills-for-claude-code.md) |

Notes:
- **Not all open source.** Unreal Engine's source is visible only to registered Epic accounts, and Claude Code is not an open-source project. Calling all 20 open-source repos is loose.
- **Every stage has a check.** The list's real point is that stage: deterministic frames, clay/wireframe passes, Playwright and SwiftShader let an agent verify a scene, not just generate it.

## See Also

- [Free repos for a code-built film studio](../ai-video-creation/free-repos-film-studio-list.md), the video counterpart of this list
- [Papercraft](papercraft.md), another agent skill with deterministic three.js capture
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md): model-not-texture case study

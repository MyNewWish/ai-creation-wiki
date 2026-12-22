# Eteru-ThreeJS-VFX (SunneV): a browser studio of 4,930 game spell effects

> Sources: SunneV, Eteru-ThreeJS-VFX GitHub README and docs/STUDIO.md, collected 2026-12-22; AI for Frontend (WeChat), "打开浏览器就能调出3000+游戏特效！这个开源VFX工作室火了", 2026-12-21
> Raw: [eteru-threejs-vfx-readme](../../raw/game-engines/eteru-threejs-vfx-readme.md); [2026-12-21-eteru-threejs-vfx-3000-effects-in-browser](../../raw/game-engines/2026-12-21-eteru-threejs-vfx-3000-effects-in-browser.md)
> Updated: 2026-12-22

## Overview

Eteru-ThreeJS-VFX (SunneV/Eteru-ThreeJS-VFX, Apache-2.0) is a **procedural VFX studio that runs in the browser**. It uses Three.js and WebGL 2, with no install, no build, no Node and no login. At collection it had 203 stars and was created 2026-12-17.

You browse fire, water, ice, lightning, light and cosmic effects, tune them like a mixing desk, and export them to a game.

- **Why it exists.** The author built it to prepare the spell library for their own Rust + Bevy indie game, 《Atelier Eteru》. They say openly that it was **vibe-coded with AI models** (GPT Astra and Gemini Neon, per the WeChat article) and that they are not a professional VFX artist.
- **Size at collection.**
  - 4,930 presets, 561 minis, 46 blocks and 139 block parts;
  - 38 attacks, 12 fight plans and 7 surface reactions;
  - 2 choreographed duels.
  - The article, written at v2026.12.12, counted 4,925 presets. Its "3000+" headline likely counts library cards (3,397 at that version).

## Workspaces

| Workspace | What you do there |
|---|---|
| VFX Catalog | browse 4,930 presets with live previews and style comparison |
| Creative Studio | build effects from minis and blocks, with editable paths, grouped tracks, camera keys and version history |
| Combat Studio | place fighters and rehearse 38 attacks at four power levels against shields, reactive mist and surface reactions (for example, lightning that follows a puddle around dry ground) |
| Scenes | two duels (Archmage Gothic, Meadow Aqueduct) with shot selection and timeline scrubbing |
| Survival | a free single-player wave game that grew out of spell testing: 15 heroes, 19 spells, a three-phase boss, playable on phones |
| Export | Three.js module, JSON, PNG, GIF, WebM, and shader atlases for Bevy, Godot 4, Unity URP and Unreal |

## Studio features

- **Deterministic seeds.** The same seed replays the same variation, so a link reproduces an effect exactly.
- **Timeline and look.** The timeline has named phases and a camera director. There are 6 extra layers (sparks, smoke, runes) and 6 render styles, from cinematic to 15fps stepped cartoon.
- **Cost checks.** LOD 0–3 switches by distance so you can check cost.
- **Interface.** It is available in 16 languages.
- **Local MCP server with 24 tools:** live edits, variants, shader generation, GPU profiling, frame comparisons and MP4 export. An agent can tune effects directly.

## How to use it

The article recommends it as a **seed library and previs tool**. It claims designers, artists and programmers can agree a combo's rhythm in about 15 minutes. You then export to the target engine and optimise there.

The shader-atlas export is a **flipbook on a plane**, not a live particle system. That is good for a first pass, but expect to rebuild hero effects natively.

## Credits

The README credits several sources by name:

- 00GameDevs' watercolour effects (MIT trees and bushes);
- Shio VFX Lab;
- TsubuNova;
- Nightglass Kestrel pose curves;
- NixieFX particle maths.

## Compared with

- **[xianmen spell VFX](threejs-skill-vfx-xianmen.md)** hand-builds about ninety spells for one game. Eteru is a reusable catalogue and editor.
- **[Alderford game skills](../ai-game-creation/mengto-alderford-game-skills.md)** have an agent rebuild a spell from a video study. Eteru gives the agent a library and an MCP server to tune instead.

## See Also

- [Three.js skill VFX in xianmen](threejs-skill-vfx-xianmen.md)
- [Alderford game skills](../ai-game-creation/mengto-alderford-game-skills.md)
- [Three.js Game Skills](../ai-game-creation/threejs-game-skills.md)
- [Game vs graphics vs rendering engines](game-graphics-rendering-engines-landscape.md)

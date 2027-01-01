# OpenGameKit: 223 local, deterministic pixel effects, sounds, tiles and sprites with agent skills

> Sources: selimagirel/OpenGameKit GitHub README, third-party notices and metadata, collected 2027-01-01; WeChat image post "一个人做游戏，223 个资源配齐了", 2026-12-29
> Raw: [opengamekit-readme](../../raw/ai-game-creation/opengamekit-readme.md); [2026-12-29-opengamekit-223-assets-solo-game](../../raw/ai-game-creation/2026-12-29-opengamekit-223-assets-solo-game.md)
> Updated: 2027-01-01

## Overview

**OpenGameKit** (selimagirel/OpenGameKit, MIT, 69 stars at collection, created in late December) bundles **four local pixel-art and retro-audio studios** into one workbench. It has 223 verified presets, 15 shared palettes, **7 agent skills**, a CLI (`ogk`), a TypeScript SDK and an optional MCP server. It needs **no cloud API keys**, and the same seed always gives the same asset.

| Studio | Presets | What's in it |
|---|---:|---|
| **OpenFX** | 133 | Attack and spell animations, 27 blades and guns, 43 HUD widgets, 7 nine-slice panel packs, 36 `320×180` game screens such as menus |
| **OpenSFX** | 72 | A retro synth (2 pulse, triangle and noise voices, 48 kHz); seeded **variation banks**, e.g. six slightly different footsteps so steps don't sound identical |
| **OpenTile** | 13 | 47-mask **auto-tiling** (it picks the right wall piece for a corner), including a strict two-colour 1-bit set, plus 5 level generators that check the route is solvable |
| **OpenSprite** | 5 | Rigged characters Onyx, Sky and Ruby, plus a fox and a cat, with `weapon-grip` and `weapon-tip` sockets so effects attach to the blade |

## Every asset has three buttons

- **Customize:** opens the studio at that asset, palette and seed.
- **Download:** a ZIP of transparent PNG sprite sheets, `atlas.json` frame and socket data, `.wav` audio, Tiled `.tmj` or Godot 4 `.tres` resources, and an `AGENT_PROMPT.md`.
- **Use with Agent:** copies a ready prompt plus the matching `ogk` commands. For Samurai Slash, the prompt tells the agent to match your pixel scale and palette and attach the trail to the sword tip.

## Setup

- **Requirements:** Node.js 22.12+, with nothing else to install.
- **Run it:** `node bin/ogk.mjs doctor` checks all assets, then `node bin/ogk.mjs serve --port 4173` opens the workbench at `http://127.0.0.1:4173/`.
- **Install the skills:** `node bin/ogk.mjs skills install --target claude` (or `codex`, `cursor`, `agents`).
- **From the CLI:**
  - `generate` makes effects, sprites and tiles;
  - `variations` makes sound banks;
  - `compose player-sword-attack` syncs an effect and a sound into one combat event;
  - `validate` checks exported files.
- **MCP server (optional):** a workspace-confined server with `search_assets`, `generate_asset`, `compose_event` and more.

## Licence caveat

The code and procedural engines are MIT, and the procedurally generated characters (fox, cat and others) can be redistributed. **The supplied art sheets for Onyx, Sky and Ruby are © the author** and marked not redistributable. Fine to use while developing, but don't ship them in a bundle without checking.

## A good test prompt

The WeChat post's test is worth copying. Ask the agent for a sword that cuts a rope, a chest that falls, and a lid that opens **when the chest hits the floor**. Then halve the rope length and cut again. An agent that hard-coded a fixed half-second delay after the cut will open the chest in mid-air. It checks whether events follow physics or a timer.

## How it compares

- **[pixelfx](pixelfx.md)** offers 244 code-only effects; OpenFX reuses its rig math. OpenGameKit adds sound, tiles, characters and an export pipeline to engines.
- **[Pixel Grove](pixel-grove.md)** has tens of thousands of ready sprites but no sound, tiles or engine export.
- **[Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md)** makes *your* character with an image model.

## See Also

- [pixelfx](pixelfx.md)
- [Pixel Grove](pixel-grove.md)
- [Pixel-art games with AI](pixel-art-games-with-ai.md)
- [20 free repos for making a game alone](solo-game-dev-20-free-repos.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)

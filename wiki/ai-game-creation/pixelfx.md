# pixelfx

> Sources: patch-gg, pixelfx GitHub README and repository metadata, collected 2026-12-10
> Raw: [pixelfx-readme](../../raw/ai-game-creation/pixelfx-readme.md)
> Updated: 2027-01-01

## Overview

pixelfx (patch-gg/pixelfx, MIT, JavaScript) is a library of **244 pixel-art effects and animations**, each a small piece of code. As of collection: 12188 stars; created 2026-10-30. It also ships a Claude Code skill for making new effects "the way a picky pixel artist would: draft, render, look, refine".

## What's in it

- **Categories:** fire, explosions, water, ice, lightning, sci-fi, melee, impacts, projectiles, spawn & death, arcane, holy, shadow, status, nature, weather, UI, pickups, transitions and critters, plus twelve chained "moves".
- **Acting.** Effects involving a character are acted out: wind-up, release, impact, recovery.
- **Files.** Each effect is a file at `src/fx/<category>/<name>.js`.
- **Usage:**
  - Import directly into a browser game (canvas, Phaser, PixiJS, Kaplay, three.js), with no dependencies.
  - Play, recolor and mirror effects in the gallery.
  - Export sprite sheets for any engine.
- **Credits.** The method follows Hugo Duprez's "How to make (good) pixel art effects with Claude" (code is clay, trust your eyes, feed your references), and some effects adapt his Sprite Fusion code.
- **Patch.** Also available as a block on Patch for starting a browser game.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Making real pixel-art games with AI](pixel-art-games-with-ai.md), eight rules (grid, scaling, palette, light, layers, motion, snapping, numbers)
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md): agent skills for full 2D move sets, maps and single-HTML playable games from one request
- [20 free repos for making a game alone](solo-game-dev-20-free-repos.md): engines, assets, play-testing and agent layers; install three first (Phaser/Three.js + Rapier + pixelfx/ACE-Step)
- [Pixel Grove](pixel-grove.md): 44,000 CC0 animated pixel sprites drawn purely in JavaScript (8,800 subjects × 5 styles), with an llms.txt index for agents
- [OpenGameKit](opengamekit.md): 223 local, seeded pixel effects, retro sounds, auto-tiles and rigged sprites with 7 agent skills, CLI and MCP (MIT code)

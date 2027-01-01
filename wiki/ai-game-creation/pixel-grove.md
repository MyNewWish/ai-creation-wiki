# Pixel Grove: 44,000 animated pixel-art sprites made only of code (CC0)

> Sources: goemon-labs/pixel-grove GitHub README, llms.txt and repository metadata, collected 2026-12-31
> Raw: [pixel-grove-readme](../../raw/ai-game-creation/pixel-grove-readme.md)
> Updated: 2027-01-01

## Overview

**Pixel Grove** (goemon-labs/pixel-grove, **CC0 1.0**, 237 stars at collection) is a library of **44,000 animated pixel-art sprites with zero image files**. Every sprite is a small JavaScript function that draws itself on an HTML canvas at **12fps**. That means no broken asset paths, no build step and no dependencies. The creator, @Goemon_Tokyo, made them with spare Codex tokens rather than an image generator, and keeps adding batches.

- **8,800 subjects × 5 styles:** 8-bit, 16-bit, 1-bit monochrome, Hi-Bit and isometric. Each style is drawn separately, not resized or recoloured.
- **Subjects:** knights, witches, foxes, monsters, swords, shields, food, buildings, effects such as a campfire, **game UI** such as heart health bars, and **web UI icons** such as mail, bell, cart and search.
- **Free for commercial use, with no attribution needed** under CC0.

## Using it

**Browse and export.** The web catalogue (the repo's GitHub Pages site) lets you search in English or Japanese and compare styles side by side. You can export as:
- **Copy JS** or **Copy SVG**;
- **PNG** at 1x, 2x or 4x;
- a **sprite sheet**;
- an **animated GIF**;
- HTML or JS, singly or in bulk.

**In code,** a sprite returns a canvas for a given frame:

```js
ctx.drawImage(knight_16bit(frame), player.x, player.y);
```

**Built for coding agents.** `llms.txt` indexes all 8,800 subjects by ID, key, Japanese name, category and style. Claude Code, Cursor or Codex can look one up and drop it into your game. Sprites come in batch files of 10: `collection/{batch}-{style}.js`.

**Size:** the full collection is several hundred MB of JavaScript (about 432M in the clone). Copy only the batches you use.

## How it compares

- **[pixelfx](pixelfx.md)** is the same idea, code instead of images, but for **effects** (244 of them). Pixel Grove covers **characters, items and icons**.
- **[Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md)** makes *your own* character in a consistent style with an image model. Pixel Grove is a ready-made, style-consistent stock library you can use for prototypes and game-jam games today.

## See Also

- [pixelfx](pixelfx.md)
- [Pixel-art games with AI](pixel-art-games-with-ai.md)
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md)
- [20 free repos for making a game alone](solo-game-dev-20-free-repos.md)
- [OpenGameKit](opengamekit.md): 223 local, seeded pixel effects, retro sounds, auto-tiles and rigged sprites with 7 agent skills, CLI and MCP (MIT code)

# nb3-pixel-character-craft: an agent skill for game-ready pixel sprite sheets with Nano Banana 3

> Sources: cayden970207/nb3-pixel-character-craft README and repository metadata, collected 2026-12-26; 逛逛GitHub (WeChat), "这 10 个新出炉的 GitHub 开源项目，一个比一个有意思", 2026-12-26
> Raw: [nb3-pixel-character-craft-readme](../../raw/ai-game-creation/nb3-pixel-character-craft-readme.md); [2026-12-26-ten-new-github-projects-roundup](../../raw/ai-coding-agents/2026-12-26-ten-new-github-projects-roundup.md)
> Updated: 2026-12-27

## Overview

nb3-pixel-character-craft is an **agent skill** for Claude Code, Codex and similar tools. It turns your character into **true-pixel 2D game sprite sheets** using **Nano Banana 3**. It's part of the author's "Pixel Barista" collection of pixel-art game skills.

**Status at collection:** 1851 stars, created 2026-12-13, last push 2026-12-18.

**Licence:** the mannequins, starters, pose cards and samples are **CC0 1.0**; the code, viewer and docs are **MIT**. The bundled assets are stated to be clean-room originals that are free for commercial games. Characters you generate with Nano Banana 3 are subject to Google's terms.

## How it works

1. **Pick a style starter.** There are 15 bundled starter cards in several archetypes and art styles. Nano Banana 3 restyles one into your character or pet.
2. **Stamp it onto a pose mannequin.** CC0 procedural mannequins use two-bone IK to supply walk cycles, directions and poses, so the image model copies **poses, not proportions**. That's what keeps frames consistent.
3. **Extract and mirror.** Scripts cut the generated strip into native-pitch pixel frames, with a chroma key, no anti-alias blur and fixed slots against jitter. They then **auto-mirror** the opposite directions.
   - **8-direction isometric:** only 5 of 8 directions need generating, a 37.5% saving.
   - **4-direction top-down:** S / E / N, with W mirrored.
4. **Import.** It assembles a sprite sheet, and an import guide gives pivots and FPS for Godot 4, Unity, Phaser 3 and RPG Maker.

## What's in the box

- **Sizes and views.** Archetypes from 32 px chibi to 128 px heroic, in isometric 8-way, top-down 4-way and side-scroller (idle, walk, run, jump) views.
- **Animals.** V3 adds four-legged pets (cat, Shiba, teacup piggy, spirit fox), with agent-adjustable sliders for head, body, legs, muzzle, ears and tail.
- **Everyday NPC actions.** 14 action skeletons such as sleeping, eating, chatting, bowing, waving and stretching. The article's example: send your noodle-shop owner and get a 4-frame wave.
- **A local viewer** with integer scaling, a compass inspector and a WASD sandbox.
- **Two modes.** Mode A uses the agent's own image tool or API. Mode B runs without an API: the agent prepares the prompts and reference images, you paste them into Gemini or AI Studio in the browser, and the agent processes the results.

## Why it matters

Pixel sprites are where generic image models fail most: wrong pixel grid, blur, and characters that drift between frames. Fixing the **skeleton and grid in code** and letting the model only **restyle** is the same pattern of AI working inside a fixed scaffold as in [Spine AI Generator](../ai-3d-and-motion/spine-ai-generator.md) and [Rigby2D](../ai-3d-and-motion/rigby2d.md). Expect to touch up details by hand. The repo's metrics come from its own samples.

## See Also

- [Spine AI Generator](../ai-3d-and-motion/spine-ai-generator.md)
- [Rigby2D](../ai-3d-and-motion/rigby2d.md)
- [Live2D Forge](../ai-3d-and-motion/live2d-forge.md)
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md)
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md): agent skills for full 2D move sets, maps and single-HTML playable games from one request

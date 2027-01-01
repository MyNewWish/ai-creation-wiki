# Making real pixel-art games with AI: eight rules

> Sources: 砖笔刀 (WeChat), 如何用 AI 制作真正的像素风游戏 (translation of How to Make Real Pixel Art Games with AI), 2026-12-17
> Raw: [2026-12-17-how-to-make-real-pixel-art-games-with-ai](../../raw/ai-game-creation/2026-12-17-how-to-make-real-pixel-art-games-with-ai.md)
> Updated: 2027-01-01

## Overview

Pixel art is a popular style for AI-made games, and most AI pixel art looks rough. This guide argues the cause is that pixel art is a craft with rules nobody tells the AI. Following the rules won't make a game beautiful, but breaking any one makes it look cheap.

The guide is a Chinese translation. It also describes how the Mopan platform's Pixel Art Game Skill implements each rule.

**Two failure sources:**
- **Image models** imitate big pixels inside a thousand-pixel image with no real grid. Their "pixels" vary in size, their edges are soft, and they use thousands of colours.
- **Coding agents** scale the canvas by 2.37× to fit a window, tween sprite scale for "juice", fade particles with alpha, and draw scores in system fonts. Each habit invents new pixel sizes or off-palette colours.

**Counter-example:** Shikhar's platformer demo 《Emberwick》 contains no image files; every pixel is drawn by code. The guide says it was made in one day "用 Fable 5.2 加 fal MCP". It uses:
- a 640×360 grid;
- a 72 色 palette;
- stepped light falloff;
- layered depth.

The author open-sourced the method as the agent skill **pixelcore**. Shikhar also wrote [Papercraft](../ai-3d-and-motion/papercraft.md).

## The eight rules

1. **One grid.** Fix the art-pixel canvas before drawing anything, and draw every asset for it.
   - Mixed pixel sizes on one screen are "mixels" (「每当有人混用像素分辨率，就有一位天使死去」, per Celeste artist Pedro Medeiros).
   - Celeste uses 320×180. Godot recommends 640×360 because it scales by whole numbers: 2× for 720p, 3× for 1080p, 4× for 1440p, 6× for 4K.
   - Tiles are 8, 16 or 32 px. Generated characters need about 48 像素 of height for a readable face, so with generated art use 640×360 and characters about 64 像素 tall.
   - Text uses a pixel font: m5x7 for Latin, Fusion Pixel for CJK.
2. **Crisp scaling, smooth camera.**
   - Upscale once, by a whole number, with nearest-neighbour sampling. On odd screen sizes, letterbox, show more world, or use a sharp-bilinear filter.
   - Draw the world on whole pixels, but apply the camera's fractional offset at screen resolution.
   - Use a fixed timestep so the game runs the same at 60Hz and 120Hz.
3. **One palette.**
   - Usually 16 到 64 色. Give each material a ramp that shifts hue: darks toward purple, lights toward yellow.
   - Value matters more than hue, so check a grayscale screenshot.
   - Pick an existing palette from Lospec, and snap computed colours back to it.
   - Dither to hide banding, but make the dither pattern move with the world, not the screen.
4. **One light source.**
   - Shade with flat clusters lit from one direction (usually top-left), using selective outlines.
   - Avoid pillow shading, banding and stray pixels.
   - Hand-painted light suits most games. Computed light needs normal maps (Laigter), stepped falloff and snapping back to the palette.
   - Never use a translucent yellow circle as a "lamp".
5. **Depth from layers.**
   - Stack sky, far hills, trees, the gameplay layer, foreground, effects and UI, with parallax. Farther layers are paler and lower in contrast; the gameplay layer has the most contrast.
   - The foreground must never hide anything walkable or interactive, and the UI never moves with camera shake.
   - Built-in support: Godot's Parallax2D, Unity's Sorting Layers, Phaser's setScrollFactor.
6. **Whole-pixel motion.**
   - Animate frame by frame, with per-frame durations. Draw squash and stretch in pixels; never rotate or stretch sprites in code.
   - Particles step darker through the palette instead of fading with alpha.
   - Run cycles of about 6 frames work best (Slynyrd). For rotations other than 90°, redraw or use RotSprite, which Aseprite includes.
   - Choose whole-pixel or smooth sub-pixel movement once per game.
7. **Snap generated art to the grid.** 「AI 根本不知道像素是什么」, as the unfake.js author says. The cleanup pipeline:
   1. infer the real pixel size and grid offset;
   2. take the **most frequent** colour per cell, never the average;
   3. reduce to the palette;
   4. harden the alpha so each pixel is fully opaque or fully transparent;
   5. fix the rest by hand.

   MIT tools that do this: Pixel Snapper, unfake.js and proper-pixel-art. Fit the grid to the art's natural density instead of crushing detailed art into a tiny sprite. For consistency, reuse one style sentence verbatim and use the first approved asset as the reference for the rest.
8. **Write the rules as numbers.** Adjectives like "pixel style" summon an average look; numbers can be followed and checked. The guide's copyable spec:
   - 640×360 with whole-number scaling only;
   - 32×32 ground tiles and a 64 px hero;
   - a 32–48 色 palette with 4–6 colours per material;
   - light from the top-left, with lamps drawn as two or three colour rings;
   - five parallax layers;
   - 6–8-frame walk cycles;
   - one pixel font;
   - an explicit avoid list: CRT scanlines, synthwave sunsets, neon rain, glowing mushrooms, black outlines on everything.

## Skills and checks

Open pixel-art agent skills, all MIT, installed with `npx skills add <owner>/<repo>`:
- **codixel:** reference image to pixels, animation and a sprite sheet; works with any engine.
- **pixel-art-studio:** the agent places pixels by script, checks the result and fixes it. It includes a snap-to-grid tool.
- **pixelcore:** lit, layered pixel art with its own WebGL2 engine. It is heavy and tied to that engine.
- **aseprite-ai-artist:** the agent draws inside Aseprite.
- **sprite-stacking** (Daniel White): fakes 3D by stacking pixel slices, the technique made famous by Moppin's 《NIUM》. Give it four views of an object and it carves a voxel volume, slices it and builds a rotating previewer.

**Make the agent measure rather than eyeball:**
- the colour count on screen must not exceed the palette size;
- every art pixel must be the same size, equal to the declared scale;
- the player and hazards must stay distinct in grayscale;
- give crops of the busiest area, at 1× and scaled up, to a fresh agent that has never seen the game.

pixelcore's line: 「第一个能跑的版本是灰盒，不是交付物」. The first version that runs is a greybox, not the deliverable.

## See Also

- [pixelfx](pixelfx.md), 244 pixel-art effects as code
- [Papercraft](../ai-3d-and-motion/papercraft.md), the same author's numeric style rules for pop-up paper worlds
- [tibo.dog and pstack](tibo-dog-pstack.md), whose pixel art is drawn in code from one shared palette
- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [Three.js Game Skills](threejs-game-skills.md)
- [AgentOffice](../ai-coding-agents/agent-office.md): pixel-art office of LLM agents (Phaser + Colyseus)
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md): agent skills for full 2D move sets, maps and single-HTML playable games from one request
- [Pixel Grove](pixel-grove.md): 44,000 CC0 animated pixel sprites drawn purely in JavaScript (8,800 subjects × 5 styles), with an llms.txt index for agents
- [OpenGameKit](opengamekit.md): 223 local, seeded pixel effects, retro sounds, auto-tiles and rigged sprites with 7 agent skills, CLI and MCP (MIT code)

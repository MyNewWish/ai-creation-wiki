# Papercraft (xikhar/papercraft)

> Sources: xikhar, xikhar/papercraft README and SKILL.md, collected 2026-12-17; 旧光与新知, 又一神级skill：自动生成无限场景的3D纸艺游戏世界，绝了！, 2026-12-04
> Raw: [papercraft-readme](../../raw/ai-3d-and-motion/papercraft-readme.md); [2026-12-04-papercraft-skill-3d-paper-game-worlds](../../raw/ai-3d-and-motion/2026-12-04-papercraft-skill-3d-paper-game-worlds.md)
> Updated: 2026-12-21

## Overview

Papercraft is an MIT-licensed agent skill by Shikhar (@xikhar). It builds games, interactive scenes, web pages, animations and videos in one pop-up papercraft style, for any subject. The look:
- printed cardstock pieces with thin cut edges that fold up on hinges from a printed ground;
- soft shadows coloured by the world;
- a tilt-shift macro lens looking down into the world;
- calm hinge motion and soft paper sounds.

It was distilled from a shipped three.js pop-up game. The WeChat article names that game Papertrails (xikhar.github.io/papertrails).

It installs with `npx skills add xikhar/papercraft`, or by copying `skills/papercraft/` into an agent's skills folder. It works with agents that support Agent Skills (Claude Code, Codex, Cursor, Gemini CLI, OpenCode). Web pages and games need only a browser. Rendering mp4 needs Playwright with Chromium and ffmpeg. No model account is needed: everything can be made in code. You can optionally bring your own images, video or 3D, or use a local model or fal.

The article's key point is that this is geometry, not image generation. An image model redraws pixels for each camera angle. Papercraft builds a real 3D paper structure, so the camera can orbit, pass under a bridge or push in on a cut edge, and every render is the same world (「每一次渲染都是同一个世界」).

## The rules as numbers

The 32349-byte SKILL.md (version 0.8.0; the article calls it 33KB) opens with twelve numbered material rules. The article stresses they are parameters to code against, not style adjectives:
- **Thickness:** card 1.5-3 % of the hero's height; thinner reads as a sticker, thicker as foam board. Form only from cutting, folding, layering and slotting: a tree or tent is two printed flats slotted at 90°, a house is a folded box.
- **Light:** dead matte, no specular. One low key 45-65° off the camera axis, with shadows tinted by the world (amber by day, violet-blue on snow, navy at night), never grey or black.
- **Prints and edges:** each print is a layered paper collage of 3-5 inks in 3+ value steps. The cut edge is a thin dark-brown line ~1.5-2.5 px with a pale highlight only on the lit side.
- **Lens:** 24-32° vertical FOV, camera 40-55° down, no horizon or sky. The sharp band is 36% 到 45% of the frame.
- **Density:** 100-250 pieces of ~20 kinds in frame. The hero is the scale figure: 3.6 units in 3D, 6% 到 10% of a 16:9 frame's height, built from 10 到 20 cards.
- **Motion:** paper only rotates about creases. It rises with 8-15 % overshoot and a 2-3 cycle quiver, still by ~1 s, with parts staggered 0.05-0.1 s. Nothing scales, stretches or fades in.
- **Built ground:** anything walked on, under or into (bridges, stairs, ramps, doorways) is built in 3D, and walking collides with the same geometry.
- **Sound:** procedural paper foley (warm, crisp or soft), at least ~0.5 s apart. Under music, the paper peak sits 16-20 dB below it.

## What the kit contains

- **`assets/lib/`** — the plumbing:
  - `paperkit-3d.js` and `paperkit-2d.js` for cards, hinges, folds, soft shadows and the macro lens;
  - `paper-motion.js`, `paper-sound.js` and `paper-music.js` (felt piano, harp and bells, live or offline);
  - `paper-life.js` for weather, flyers, smoke and creatures.
- **Two templates:**
  - `popup-3d` (three.js) has an optional hero, so it also suits dioramas and films;
  - `popup-2d` (Canvas 2D) has a walking hero.
  - Each has a replaceable `scene.js`.
- **Scripts:**
  - `capture.py` renders headless stills and MP4s at standard sizes (16:9, 9:16 Reel, square, 4:5, 4K) with `--audio`. It reports build time, slow prints, hero clipping and page errors.
  - `review_video.py` makes contact sheets and loop checks.
  - `measure.py` computes look metrics such as the sharp band.
- **References and gallery:** 17 reference files loaded on demand, and an offline gallery album with five worlds from the source game, sixteen studies and six filmed transitions.

The workflow asks the agent to work in a fixed order:
1. Write a paper spec.
2. Prove the material on one test card.
3. Design 15-25 kinds of piece for the brief.
4. Seed every random choice and drive motion from a fixed-step clock, so captures are deterministic.
5. Measure and critique.
6. Report honestly what was verified.

The article's author ran the default template scene locally. The render script printed a 14.8 秒 build, 425 paper pieces, 1005 printed patterns and 363 standing cards in frame.

## Uses and limits

Named uses:
- pop-up landing pages;
- paper shorts and vertical Reels;
- game prototypes and level sketches;
- teaching breakdowns;
- children's content.

The article's rule of thumb: for one picture an image model is faster; for a world you can walk, orbit and film, use this. The skill says it is not for real folding instructions or printable craft patterns. The numbers are tuned to one look; the brief overrides them, but the style itself is fixed.

## See Also

- [img2threejs](img2threejs.md), another agent skill that writes Three.js scenes from code
- [teardown](teardown.md), agent-built Three.js interactive simulators
- [Papermorph](../interactive-learning/papermorph.md), a skill that turns stories into narrated, animated web lessons and puppet picture books
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Making real pixel-art games with AI](../ai-game-creation/pixel-art-games-with-ai.md), on the same author's pixel engine pixelcore and the Emberwick demo
- [cinecode](../ai-video-creation/cinecode.md): a film-making skill rendering three.js/Canvas pages to MP4
- [lemo-animi](../ai-video-creation/lemo-animi.md): one-line stop-motion shorts; image sheets animated in code, no video model

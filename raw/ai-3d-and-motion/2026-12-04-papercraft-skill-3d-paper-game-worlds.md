# 又一神级skill：自动生成无限场景的3D纸艺游戏世界，绝了！

> Source: https://mp.weixin.qq.com/s/Rh_LRRJxIanoZ3yScbG0vQ (WeChat article by 旧光与新知)
> Collected: 2026-12-17
> Published: 2026-12-04

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- Papercraft (github.com/xikhar/papercraft) is an open-source Agent skill that builds games, web pages and animations under the physical rules of paper. From a one-line description it writes code that builds a scene as cardstock: flat sheets with thickness, cut, folded, layered and slotted, standing on a printed ground and shot through a tilt-shift macro lens. Outputs: an openable web page, a game with a walking character, or a rendered mp4.
- Difference from image generation is geometry: an image model returns pixels and reinvents them per camera angle; Papercraft builds a real 3D paper structure, so the camera can orbit, go under a bridge or push in on a cut edge, and every render is the same world. Short quote: 「每一次渲染都是同一个世界」.
- The skill pack has a 33KB SKILL.md that opens with twelve hard rules — parameters you can code against, not a style description.
- Rules cited: card thickness 1.5% 到 3% of the hero's height (thinner reads as a sticker, thicker as foam board); form only from cutting, folding, layering and slotting (trees, palms, cacti, pillars, tents are two printed flats slotted at 90 度; houses are folded boxes); dead matte, no specular; one low side key light 45 到 65 度 off the camera axis and 45 到 55 度 up, shadows tinted by the world (amber on warm ground by day, pale violet-blue on snow, deep teal underwater, navy at night), never grey or black; each print is a layered paper collage of 3 到 5 inks with at least 3 value steps; cut edge a thin dark-brown line about 1.5 到 2.5 pixels; macro lens with vertical FOV 24 到 32 度, camera 40 到 55 度 down, no horizon or sky, sharp band only 36% 到 45% of the frame, max blur radius 12 到 18 pixels at 1080p.
- Density (rule eight): 100 到 250 paper pieces of about 20 kinds per frame, in groups of 4 到 8 different things, at most 3 of the same kind at once. The original game's play frames usually show 270 到 320 standing cards.
- The hero is the scale reference, 3.6 units tall, 6% 到 10% of a 16:9 frame's height, itself a small model of 10 到 20 cards that turns to face its travel and swings its limbs with distance walked.
- measure.py reads a render and outputs the sharp-band height, blank ratio and palette saturation to judge whether a frame is full.
- The author's local run of the template's default scene: build 14.8 秒, 425 paper pieces, 1005 printed patterns, 12.4 megapixels, 363 standing cards in frame — printed by the render script itself.
- Motion (rule ten): paper only rotates about creases; rise fast with 8% 到 15% overshoot, 2 到 3 quivers, still within 1 second; fall soft with a light slap; parts staggered 0.05 到 0.1 秒; no scaling, stretching or fading. Anything walked on (piers, stairs, ramps, doorways) must be built in 3D; walking uses the same geometry, so railings, walls and water block the hero.
- Sound: paper-sound.js synthesizes paper friction from noise in warm, crisp and soft presets, one per action, at least 0.5 秒 apart; paper-music.js synthesizes felt piano, wooden-hall reverb, harp and bells, live or offline. With music, paper sound peaks 16 到 20 分贝 below the music peak.
- capture.py --audio mixes paper sound and music into an mp4: H.264, yuv420p, BT.709, faststart.
- Seven-step world design: read the brief (place, culture and era, season, weather, time, scale, mood, must/must-not items); read reference images (they govern how it looks, the brief governs what is in it); choose the ground; choose structures by culture and climate; define 15 到 25 kinds of paper piece; define 3 到 5 kinds of life (weather, flyers, chimney smoke, cloud shadows, creatures with behaviours); derive the palette. Write a paper spec first and prove the material on a test card.
- Output formats: 16:9, 9:16 Reel, 1:1, 4:5, 4K master, 2.39 ultrawide, 1998×1080 at 1.85, and phone web pages; framing follows the short side and vertical frames keep the subject clear of platform captions.
- Two templates: popup-3d (three.js, fixed harness, optional hero, suits films) and popup-2d (Canvas 2D, requires a hero, suits walking web scenes); both swap in your own scene.js.
- capture.py runs in a headless browser on a fixed-step clock with all randomness seeded, so a video renders identically every time; it reports build time, slowest print, whether the hero's cards intersect, and page errors.
- Install: npx skills add xikhar/papercraft, or copy skills/papercraft/; follows the Agent Skills open standard; works in Claude Code, Codex, Cursor, Gemini CLI, OpenCode. Web/game only needs a browser (three.js from a CDN); mp4 needs Playwright (with Chromium) and ffmpeg.
- The skill was distilled from a released three.js pop-up card game called Papertrails, playable at https://xikhar.github.io/papertrails/.
- Use cases named: brand landing pages as pop-up books, paper shorts for social media, game prototypes and level sketches, structural breakdowns for teaching, children's content, handmade-looking visual assets. For a single image an image model is faster; for a whole world to walk, orbit and film, use this.
- Author: Shikhar (@xikhar), MIT licence.

# ASF：让AI用一张角色图，做出整套游戏素材 (Agent Sprite Forge: a full asset set from one character image)

> Source: https://mp.weixin.qq.com/s/_u2cdbDfl1akQHEOmqItdw
> Collected: 2026-12-31
> Published: 2026-12-31 (WeChat image post; account name not shown)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English. GitHub metadata collected 2026-12-31: 0x0funky/agent-sprite-forge 15667 stars, last push 2026-12-29.

## Facts the wiki cites

- The usual blocker: AI can draw a pixel swordsman, but keeping the same face, cloak and sword across walk, run, jump and slash, plus aligning sizes, timing and sliding feet, takes half a day.
- ASF's three main production skills: generate2dsprite (characters, action frames, props and effects); video2dsprite (turn a video into character animation assets); generate2dmap (game maps, scenes and playable prototypes).
- It uses the image and video models you already have to go from one character image to idle, walk, run, jump, attack and hit, exported for Godot 4, Aseprite and similar tools.
- Three animation routes: draw keyframes and in-betweens directly; extract frames from a motion video; or use a motion video as reference and redraw it as pixel frames in one consistent style.
- The agent orchestrates, image and video models draw, and scripts handle background removal, pixel-grid alignment, size unification, animation timing, sliding feet and duplicate-frame checks; problems are fixed in a targeted way, and the developer confirms hand grips and facial details.
- It also makes maps, weapons, equipment, props and effects, and can combine assets into an HTML game prototype playable in the browser.
- Suggested first prompt: use Agent Sprite Forge to design a 2D pixel character from scratch; show the concept art first, then after confirmation make idle and walk animations and a GIF preview. Or call the character skill explicitly with $generate2dsprite.

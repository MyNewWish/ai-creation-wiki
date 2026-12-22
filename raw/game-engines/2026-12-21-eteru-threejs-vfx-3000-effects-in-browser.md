# 打开浏览器就能调出3000+游戏特效！这个开源VFX工作室火了 (3000+ game effects in the browser: an open-source VFX studio takes off)

> Source: https://mp.weixin.qq.com/s/ltFaTXJ-V5Gv7u4HXeo_0A
> Collected: 2026-12-22
> Published: 2026-12-21 (WeChat account AI for Frontend)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- The headline promises 3000+ game effects in the browser.
- Eteru-ThreeJS-VFX is free and open source (Apache-2.0), built on Three.js + WebGL 2, zero install and zero build, running in the browser.
- The author SunneV made it to prepare a skill library for their own indie game 《Atelier Eteru》 (Rust + Bevy), "vibe coding" it with the latest AI models (GPT Astra + Gemini Neon), and gave it back to the community. The author says openly the tool was vibe-coded and that they are not a professional VFX artist, and welcomes feedback from real effects artists.
- Version v2026.12.12 counts: 4,925 playable presets; 561 reusable mini components; 46 editable blocks; 38 attack variants; 7 surface reactions; 2 complete duel storyboard scenes.
- Effects are deterministic: the same seed reproduces an effect exactly, for sharing and iteration.
- Timeline scrubbing frame by frame with named phases; a camera director that frames shots; wind, stage and day/night switches.
- Palette and colour wheel; up to 6 extra layers (sparks, smoke, runes); 6 render styles, from cinematic to 15fps stepped cartoon.
- Combat Studio places two sides and rehearses attacks, shield breaks and surface reactions; Scenes holds full duel storyboards (e.g. a Gothic archmage duel) with multi-camera switching.
- Built-in LOD 0–3 that switches by distance to check cost.
- Exports: Three.js modules; GIF / WebM / PNG / sprite sheets; baked shaders (shader atlas) for Bevy, Godot, Unity and Unreal.
- No Node, no login, no install; opens in a phone browser for preview, though tuning is better on desktop.
- The article's claim: designers, artists and programmers can settle a combo's rhythm together within 15 minutes; it suits a seed library and early visual previs before final optimisation in the target engine.
- A local MCP server with 24 tools lets AI agents operate the effects directly.
- Links: online studio at sunnev.github.io/Eteru-ThreeJS-VFX; GitHub SunneV/Eteru-ThreeJS-VFX.

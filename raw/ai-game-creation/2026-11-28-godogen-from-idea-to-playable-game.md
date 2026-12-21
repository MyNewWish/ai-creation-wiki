# 从点子到能玩的小游戏，Godogen 能帮什么忙？

> Source: https://mp.weixin.qq.com/s/NyR20ToSADC5DN8Z3_eybQ (WeChat article by AI技能图鉴, archive 091)
> Collected: 2026-12-21
> Published: 2026-11-28

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names verbatim.

## Facts

- Godogen (github.com/htdt/godogen) gives Codex, Claude Code and Antigravity two skills: an engine guide to build the project, and a toolset for images, models and sound.
- Worked example: a browser cat-courier game — top-down alley, the cat carries a box to the door matching the house number, a doorbell rings on delivery.
- The asset list records, per asset, its in-game size, file location and cost in the project notes; useful when replacing art (a cute cat image may end up taller than the door).
- engine-guide's HTML guide: orders and buttons on the web page, the walking cat and street on a Canvas; browser audio usually starts only after a first click or key press, so put it in the "start delivery" button.
- asset-gen: transparent-background sprites over the map; cycle several walking poses so the tail sways; separate sound effects for doorbell and footsteps; make the cat first and use it as a reference image so boxes and signs share the style.
- Progress checks: the agent can take a screenshot or record a video per the engine guide — screenshots show whether door numbers are big enough, video shows whether the box follows the cat around corners.
- With godogen_assets: 3D models from reference images (including tape on a box); Blender by the asset guide for sized modular shelves; rigging humanoid models and making them walk and run; voice lines with lip sync.
- Godot 4 guides in C# and GDScript (GDScript for a desktop game you keep editing in the Godot editor); Bevy for Rust; with an existing project the agent follows its engine.
- Babylon.js has built-in physics and particles; three.js makes fine-tuning materials and lighting easier. Godot can lay out shots and animation and record frame by frame along a timeline, capturing scene audio too, for a short film with narration and music.
- Install: Node.js, then `npx skills add htdt/godogen` in the project; choose your AI; both skills installed, loaded as needed. Local 3D, voice and SFX need an NVIDIA GPU with godogen_assets; cloud: GPT-Image for transparent characters and small animated sprites, services for music; set a budget with API keys; the AI asks before the first paid call.

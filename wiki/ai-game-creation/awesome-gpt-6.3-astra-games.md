# awesome-gpt-6.3-astra-games (momozi1996)

> Sources: momozi1996, awesome-gpt-6.3-astra-games README, games.yaml and prompt file, collected 2026-12-19; 2026-12-23 update collected later; 即刻学习吧, GPT-6.3 Astra 制作的 295 个游戏合集，在浏览器打开即玩, 2026-12-18
> Raw: [awesome-gpt-6.3-astra-games-readme](../../raw/ai-game-creation/awesome-gpt-6.3-astra-games-readme.md); [2026-12-18-295-gpt-6.3-astra-browser-games](../../raw/ai-game-creation/2026-12-18-295-gpt-6.3-astra-browser-games.md); [awesome-gpt-6.3-astra-games-readme-2026-12-23](../../raw/ai-game-creation/awesome-gpt-6.3-astra-games-readme-2026-12-23.md)
> Updated: 2026-12-26

## Overview

awesome-gpt-6.3-astra-games is a community-curated list (code MIT, list content CC BY 4.0) of browser-playable games made with GPT-6.3 Astra or comparable models. It is unofficial.
- It stores only links and short descriptions; no game content is mirrored. Model attribution follows each author's public claim.
- The Chinese README lists 295 条收录. The English README still shows 215 Entries from its 2026-12-15 update.
- Since December 16 there is also a website at momozi1996.github.io/ai-games.
- READMEs exist in Chinese, English, Japanese and Korean.

The list started on 2026-12-13 and grew in four batches over five days: 56, 98, 61 and 80 entries. That growth tracks the burst of one-shot browser games that followed GPT-6.3 Astra's release.

## What is in it

Counts below are from `games.yaml` at collection:
- **Status** comes from a link check, not a playtest:
  - 56 checked as playable;
  - 191 reachable but not played;
  - 23 failed to load (not necessarily dead) and 9 returned HTTP errors;
  - the rest are store pages, demos, download pages or region-locked.
- **Most common tags:** 3D (104), indie (48), exploration (36), racing (33), simulation (24), shooting (22), casual (19), driving (18), puzzle (14) and Three.js (11). Heavy 3D in the browser dominates.

Notable entries:
- **Aftershock** (Matt Shumer): a first-person city destruction sandbox on Spawn, with a rocket launcher, grappling hook, bulldozer and multiplayer. The list calls it a GPT-6.3 Astra one-shot with 5 万 players on launch day.
- **Mossmere** (Ethan Mollick): a living miniature fantasy town whose residents, economy and relationships evolve, up to 12× speed. Every building can be entered.
- **Pixtown:** pure JavaScript with no engine. 3100 residents and 461 buildings run in a phone browser, each resident with needs, schedules, relationships and finances.
- **Emberfall: The Hollow Below:** a code-only pixel dungeon RPG under 1MB. Its own engine renders 3D as pixel art. It has three classes, a town and dungeon bosses.
- **OpenShanshui** (flowith): 17 hand-drawn Nano Banana 3 peaks expanded into 570 real 3D peaks, as a 10km web flight game. It is MIT open source.
- **Others:**
  - Whisker Bay, a cat simulator said to be one-shot in an hour;
  - Métro Paris Simulator, a 1:1 Paris metro;
  - Frostline: Snow Chase, ski racing with day, dusk and aurora lighting;
  - 云冠谷, a Chinese-language fantasy exploration game with two mounts.

## The prompt file

A separate file collects the public prompts behind the games. As of 2026-12-14 it held 58 个可复制指令单元 from 24 个原帖. The Chinese README later reports 165 units, of which 50 are generic workflow templates, not new games.

The curators are careful about what the file claims:
- they never reconstruct unpublished prompts from demo videos;
- they treat words like AAA, photorealistic or 60 FPS in a prompt as goals, not verified results.

The prompts show two styles:
- **Long one-shot specs.** HOLLOW WAKE targets Dead Space (2023) fidelity in Three.js. SHUTO / EDENFALL asks for a Forza Horizon-style open world with Blender, Three.js and WebGPU. Both are followed by an "AAA polish" round.
- **Short iterative nudges.** Mossmere was six rounds. It started from "build a fantasy town simulator, it should look like a stunning precious diorama" and went on with feedback like "this is too cartoony" and "keep iterating and improving it".

## Update: 405 entries and two more models (2026-12-23)

By the 2026-12-23 commit the list had grown to **405 entries in 21 collections**, with 207 prompt units. The repo had 296 stars and 46 forks.

- **Now multi-model.** Every `games.yaml` entry carries a `model` field taken from the author's public declaration: GPT-6.3 Astra 394, Claude Opus 5.6 9, GPT-Ada 2.
  - **GPT-Ada (2 entries):** CRITTERZ and Bite Size Town (how they were made: [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md)). Both are OpenAI research-preview **downloads built in Unreal, about 1.8 GB**, not browser games. The list only checked their download headers.
  - **Claude Opus 5.6 (9 entries):** for example Perigee (play as the Moon), the HARROW sci-fi survival horror on WebGPU and Blender, a retro 3D maze model-comparison sample, and a Flisk filter page of Opus-made games. Only Opus 5.6 counts; Sonnet and older Opus builds are excluded.
- **Status is still a link check.** Of 405, 56 are confirmed playable and 268 reachable but not played. 29 failed to load, and about 17 returned HTTP errors.
- **Top tags shifted toward racing and exploration:** 3D 109, exploration 53, indie 48, racing 43, casual 33, simulation 28, shooting 24, driving 22, Three.js 20.
- **Prompt units:** 207 (Astra 200, Ada 3, Opus 5.6 4). One source can span several rounds, so this is **not 207 games**.
- **Licence clarified:** code is MIT, while the list content and descriptions are **CC BY 4.0**, so reuse needs attribution. The prompts quoted in the prompt files remain their original authors' text.
- **Name-brand remakes.** Some featured prompts ask for remakes of named works, such as a *Three-Body Problem* scene or a battle from *A Record of a Mortal's Journey* that perfectly reproduces the anime. Treat these as personal experiments. Publishing or monetising a game built on someone else's IP is a different matter.

## Caveats

- Model attribution is self-reported by the game authors.
- Most entries are only checked as reachable, not played.
- Some games are heavy, load slowly or have already gone offline.
- Many entries are tech demos or sandboxes with no goal or retention loop. On that gap, see the retention and eight-stage articles below.

## See Also

- [Viral AI-made web games (late 2026)](viral-ai-made-web-games-2026.md), with deeper notes on Aftershock, Swingverse and others
- [tibo.dog and pstack](tibo-dog-pstack.md)
- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md)
- [Where a solo AI-made game earns money](../game-design-cases/four-platforms-for-solo-ai-games.md)
- [AAAWorld](aaaworld.md): human-rated benchmark of one-prompt Three.js games across several frontier models
- [Grinmoon](../game-design-cases/grinmoon.md): fighting game built overnight by 54 Claude agents; image → video → GEM-X skeleton → Blender pipeline for readable moves
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md): CRITTERZ and Bite Size Town in two weeks; dozens of prototypes, self-built tools, long runs with acceptance checklists
- [Kitewake GP: Iron Skies](../game-design-cases/kitewake-gp-iron-skies.md): 68 KB single-file 3D browser racer; two-canvas, procedural, synthesised-audio techniques

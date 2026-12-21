# awesome-gpt-6.3-astra-games (momozi1996)

> Sources: momozi1996, awesome-gpt-6.3-astra-games README, games.yaml and prompt file, collected 2026-12-19; 即刻学习吧, GPT-6.3 Astra 制作的 295 个游戏合集，在浏览器打开即玩, 2026-12-18
> Raw: [awesome-gpt-6.3-astra-games-readme](../../raw/ai-game-creation/awesome-gpt-6.3-astra-games-readme.md); [2026-12-18-295-gpt-6.3-astra-browser-games](../../raw/ai-game-creation/2026-12-18-295-gpt-6.3-astra-browser-games.md)
> Updated: 2026-12-19

## Overview

awesome-gpt-6.3-astra-games is an MIT-licensed, community-curated list of browser-playable games made with GPT-6.3 Astra or comparable models. It is unofficial.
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
- [AAAWorld](aaaworld.md): human-rated benchmark of one-prompt Three.js games (GPT-6 Astra, Opus 5.5, Fable 5.2)

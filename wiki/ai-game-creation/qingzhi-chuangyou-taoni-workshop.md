# 清智创游 and 陶泥工坊: why one-shot is poison, the economics of AI-native games, and an MCN for game creators

> Sources: 浪前 SurferGarage (WeChat), "1人3天杀进6000队前30，他说AI做游戏，Oneshot是毒药｜包仲航「清智创游」", 2026-12-18
> Raw: [2026-12-18-qingzhi-chuangyou-oneshot-is-poison](../../raw/ai-game-creation/2026-12-18-qingzhi-chuangyou-oneshot-is-poison.md)
> Updated: 2026-12-26

## Overview

**清智创游** is a Chinese AI game start-up founded in 2026 by 包仲航, a Tsinghua graduate student on leave. It builds **陶泥工坊**, an in-house multi-agent AI game creation engine, and uses it for its own games and paid custom work.

- **The headline result:** in TapTap's 21-day 聚光灯 game jam, with **over 6000 teams** of mostly three to five people, one team member built the incremental game 《三人成虎喵》 in **three days** and reached the **top 30**. Day one went on a playable prototype, and the next two on tuning number curves.
- **The founder's stance runs against the hype:** one-shot generation is like making a wish, and in the game industry it is poison. The team's internal rule is to **make the efficient AI slow down**.

This is a promotional founder profile, so treat the numbers as the company's own claims. Its arguments are still the most useful part.

## Why one-shot is poison

- **One-shot is copying, not design.** A model can spit out a prototype of a famous game because it has trained on that game many times. The hard part of a commercial game is the **post-launch** work: version iteration, hot updates and changing requirements.
- **No moat.** Whatever one prompt makes, a competitor can copy just as fast. Such games often impress visually and then fall apart once you play them.
- **Making Honor of Kings in a day with AI misses the point.** That game's strength was its adaptation and localisation design and a huge operations back end, not getting a first version out.

This matches the wiki's [eight-stage workflow](eight-stage-ai-game-workflow.md), which says not to generate the whole game first, and the [survivorship warning](../game-design-cases/ai-game-survivorship-and-distribution.md).

## The economics of AI-native games

The founder built an AI-native game in late 2025 and ran the real numbers. His definition: an AI-native game is one whose core play **stops working if you remove the AI**.
- **Only two directions had productised:**
  - natural-language play: companions, tabletop RPG, werewolf, story play;
  - AI-powered creation and UGC: for example, players generating functional decorations by typing on a management-sim island.

  Most other "AI-native" games just harness an LLM into an old design as smart NPCs or branching story, and players ask how that differs from a normal game.
- **Margins invert.** A traditional game is like a record: once it's made, an extra hour of play costs almost nothing, so the most engaged players are the most valuable. An AI game burns inference on every interaction. Core users paid about 50元, but much of that went to compute, so **the most active players became a liability**.
- **His conclusion:** general models don't understand game experience. Consumer AI-native games may have to wait for an AI-native generation with spending power.
- **So start on the supply side.** Use AI to cut the cost of making play styles humans have already **proven**, and collect expert design data along the way.

## 陶泥工坊: two agents sharing one context

- **Architecture:** an **Art Agent** handles visual style, characters, scenes and global consistency. A **Coding Agent** handles architecture, code and automated tests. They **share the project context**, which avoids "polished art, broken play" and "running code, no feel".
- **Scope:** mobile 2D and 3D games with ad, in-app-purchase or hybrid monetisation. Not 3D AAA.
- **Beta and the pivot:** about 3000 users joined the closed beta. In 2026年10月 the company **paused selling the tool**, used it internally instead, and shipped over 100 click-to-play games with no in-app purchases or ads on its 陶泥儿 platform.

## The business model: an MCN, not a platform

- **Not a platform.** In his view a platform's total revenue may be less than what one top game earns. Short video and short dramas are impulse snacks. A game makes players learn rules before the fun starts, and WeChat and Douyin mini games have already raised the quality bar beyond most AI-generated platforms.
- **Instead, an MCN for game creators,** "the 无忧传媒 of games". It incubates creator IPs with their own taste and fans. Once the brand stands, copycats end up advertising the original.
- **Incremental games as the wedge.** You start dealing 1 damage and grow exponentially to 100, 1000 and beyond, which gives certain, visible positive feedback to stressed office workers. Many leading incremental games have **completion rates over 60%**, which means brand trust and repeat purchases of a series.
- **Cash flow while the IPs grow:**
  - **B2B interactive work:** projects that used to cost 10–20万 are now delivered for 1–2万. Examples are medical demo software with 3D digital twins, museums and cultural tourism.
  - **Overseas publishing:** proven play styles localised with partners that hold Thai and North American entities, as fast as three days per game.
- **Data as the long game.** Creators' natural-language corrections are logged and turned into reinforcement-learning tasks. Several large companies already buy this data. The target is about 2000 quality games' worth of creation data to train a vertical model that "knows what is fun".

## Takeaways for solo AI game makers

- **Spend AI's speed on iteration, not on one-shot generation.** Get a prototype on day one, then tune numbers and feel.
- **Pick a proven genre with a clear feedback loop,** such as incremental games, before trying an "AI-native" one.
- **Check the inference cost per player** before putting live LLM calls in the core loop.
- **Build an identity people follow,** since mechanics are trivially copied.

## See Also

- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [AI game survivorship and distribution](../game-design-cases/ai-game-survivorship-and-distribution.md)
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md)
- [2026's indie hits and the funnel behind them](../game-design-cases/indie-hits-2026-funnel.md)
- [Where a solo AI-made game earns money](../game-design-cases/four-platforms-for-solo-ai-games.md)
- [Grinmoon](../game-design-cases/grinmoon.md): fighting game built overnight by 54 Claude agents; image → video → GEM-X skeleton → Blender pipeline for readable moves
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md): CRITTERZ and Bite Size Town in two weeks; dozens of prototypes, self-built tools, long runs with acceptance checklists
- [26 genres for solo AI game devs](../game-design-cases/ai-game-genre-matrix.md): easy-to-make × easy-to-sell matrix; AI Dungeon cost story

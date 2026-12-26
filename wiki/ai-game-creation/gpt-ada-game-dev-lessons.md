# GPT-Ada's two Unreal games in two weeks: four game-dev lessons (CRITTERZ, Bite Size Town)

> Sources: AI星踪岛 星探 (WeChat), "GPT最强旗舰Ada登场！4个必学的新一代游戏开发思路，人人都能用到", 2026-12-23
> Raw: [2026-12-23-gpt-ada-four-game-dev-lessons](../../raw/ai-game-creation/2026-12-23-gpt-ada-four-game-dev-lessons.md)
> Updated: 2026-12-26

## Overview

OpenAI introduced **GPT-Ada**, a model above GPT-6.3 Astra, and showed two **Unreal Engine games built in two weeks** with it. Both are free downloads for Mac and Windows.
- **CRITTERZ** turns an unreleased animated film into an explorable 3D world.
- **Bite Size Town** casts the player as a stapler that eats its way from an apple up to a whole house.

Epic Games COO Daniel Vogel said game development will change. **GPT-Ada is so far only open to some organisations**, so for most people the lessons matter more than the model. The claims come from OpenAI's and Epic's own posts, retold by one article.

## Lesson 1: build dozens of prototypes, then choose

In Bite Size Town's first week **even the genre wasn't decided**. ChatGPT Images 2.6 explored the look, and GPT-Ada built playable prototypes, two ideas in an afternoon. The team tried **dozens of prototypes** before choosing the stapler.

The article's recipe works with any model:
1. Pick one feeling you want players to have.
2. Have AI make three different mechanics for it, with blocks standing in for characters, 30 seconds each.
3. Let friends play, and keep the one they choose to replay.

Prove the mechanic first, then polish art and content. This is the same advice as [清智创游](qingzhi-chuangyou-taoni-workshop.md) and the [eight-stage workflow](eight-stage-ai-game-workflow.md) give: don't generate the whole game first.

## Lesson 2: build your own tools

Instead of endlessly telling the model to nudge an eyebrow up or down, the team used **Codex to build Character Studio**, a small app with controls for eyebrows, eyelids and mouth. Then they built a **3D map planner** to place characters, draw routes and write dialogue, and handed that to GPT-Ada. An hour later the quest was running in the game.

The general move: ask for a **parameter panel with sliders**, for jump height, speed, gravity and hit feedback, and tune by hand rather than in prose. It works for posters, motion graphics and web pages too.

## Lesson 3: let it run for hours, with an acceptance checklist

- **A biteable duck.** A wooden duck the player can bite got 16 large pieces and 37 small fragments. Each has its own shape, texture and material, and the wood grain lines up across the breaks. That took **4 hours** with GPT-Ada.
- **Scaled up.** Similar detail was then extended to **about 600 other items**, and a set of 3D characters came from a **12-hour continuous run**.

The habit to change is expecting a finished result on the first try. Give an autonomous agent an **acceptance checklist** covering characters clipping through walls, collision glitches and level completion. Let it run, fix and rerun, **with time and spending limits** set in advance. OpenAI also published its prompts for having the model check clipping, package a playable web build and listen to sound effects to rework them.

## Lesson 4: one character, more than one work

The film never showed CRITTERZ's furry hero Skye climbing out of a pond and shaking off water, but players can do it. GPT-Ada made that new animation from how the character moves in the film footage. Director Nik Kleverov got new ideas exploring the island as a player, and some are going back into the film.

The takeaway for artists: an old character design can become a desktop pet, a short or a game, and player feedback feeds the next version.

## Scale check

Daniel Vogel rebuilt the Maldives capital, Malé, between Friday and Monday:
- 11198 buildings;
- over 88万 scene objects;
- 24.36 MB of code, not counting characters.

## Caveats

- **Big-studio conditions.** The team had OpenAI's own model, staff and compute. Two weeks for them is not two weeks for a solo creator.
- **The model is gated.** The lessons transfer to available models such as Codex or Claude agents, but GPT-Ada itself doesn't, yet.
- **Long runs cost money.** Unattended hours burn budget, so cap them. [Grinmoon](../game-design-cases/grinmoon.md) spent 140亿 tokens, mostly on re-reading.

## See Also

- [awesome-gpt-6.3-astra-games](awesome-gpt-6.3-astra-games.md)
- [Grinmoon](../game-design-cases/grinmoon.md)
- [清智创游 and 陶泥工坊](qingzhi-chuangyou-taoni-workshop.md)
- [Don't generate the whole game first: an eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [Context Mode](../ai-coding-agents/context-mode.md)
- [Gamer (miHoYo)](gamer-mihoyo-game-agent.md): real-time vision-language-action agent playing Honkai: Star Rail quests from pixels, with sparse reasoning and memory summaries
- [Codex + UE5 over MCP](codex-ue5-mcp-workflow.md): acceptance tests in practice

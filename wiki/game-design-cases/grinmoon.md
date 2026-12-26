# Grinmoon: a fighting game built overnight by 54 Claude agents in Unreal, and why motion was the hard part

> Sources: 森罗集科技 (WeChat), "54 个 Claude Opus 5.6 智能体一晚上制作了一款顶级格斗游戏！", 2026-12-25 (retelling the creator's Reddit post)
> Raw: [2026-12-25-grinmoon-54-agents-fighting-game](../../raw/game-design-cases/2026-12-25-grinmoon-54-agents-fighting-game.md)
> Updated: 2026-12-26

## Overview

**Grinmoon** is a four-character Alice-in-Wonderland fighting game: Alice, the Rabbit, the Hatter and the Cat, on three stages. It looks like a moving comic but is 3D, with ink outlines and flat-colour shadows.

Its creator, Stefan, says on Reddit that **54 Claude Opus 5.6 agents** started from a **blank Unreal Engine project** and had a playable version overnight. His feedback before bed was acted on while he slept: Alice's face was remade and the Cat got a whole new attack set.

These are the creator's claims, retold by one article. He released a free Windows demo and his workflow files, but the game's source stays private.

## The hard part: readable motion

Earlier attempts with Fable 5.2 and GPT-6.3 Astra **stalled on motion**. A fighting game lives on players reading the wind-up, the hit and the recovery. The pipeline that worked:

1. **An image model draws the moment of impact.**
2. **A video model fills in the motion before and after.** He compared five models on the same kick:
   - Kling 4.5 Preview had the crispest limbs;
   - Happy Wan Prime was close but slower;
   - Kling 4.0 added an unasked-for spin.

   He chose Happy Wan Prime and generated **each move six times**.
3. **NVIDIA's GEM-X extracts the skeleton motion** from the video. GEM-X is one of the optional models in [RGB MoCap](../ai-3d-and-motion/rgb-mocap.md).
4. **Agents adjust key poses in Blender,** and a vision model checks the result frame by frame.

## Running 54 agents

- **Split by job.** Characters, stages and pipeline steps each went to different agents, with up to seven cloud GPUs at once.
- **A fresh agent as the new player.** After the first build, an agent that hadn't worked on the game played it from scratch and listed twelve problems. That's a cheap trick worth copying.
- **Balance by simulation.** Thousands of AI-vs-AI matches brought each character to about a **50% win rate**.

## Costs and caveats

- **Tokens:** 140亿 (14 billion), mostly agents **re-reading the project** over and over. Context management is the real bill.
- **Generation and compute:** about US$1200 for images, video, 3D and sound, plus about US$1000 of GPU time. The GPU credits were provided by Higgsfield.
- **Not yet tested with people:** nobody had played it with a gamepad, and two-player play wasn't human-tested. Hit reactions look worse than attacks, and some fast moves are hard to read up close.

The lesson matches the wiki's other game pages. AI got the game **built**, but motion readability, feel and human playtesting are still where the work is.

## See Also

- [RGB MoCap](../ai-3d-and-motion/rgb-mocap.md)
- [清智创游 and 陶泥工坊](../ai-game-creation/qingzhi-chuangyou-taoni-workshop.md)
- [Don't generate the whole game first: an eight-stage AI game workflow](../ai-game-creation/eight-stage-ai-game-workflow.md)
- [awesome-gpt-6.3-astra-games](../ai-game-creation/awesome-gpt-6.3-astra-games.md)
- [Context Mode](../ai-coding-agents/context-mode.md): hooks + sandbox + local SQLite index keep raw tool output out of the agent context (ELv2)
- [GPT-Ada game-dev lessons](../ai-game-creation/gpt-ada-game-dev-lessons.md): CRITTERZ and Bite Size Town in two weeks; dozens of prototypes, self-built tools, long runs with acceptance checklists
- [Gamer (miHoYo)](../ai-game-creation/gamer-mihoyo-game-agent.md): real-time vision-language-action agent playing Honkai: Star Rail quests from pixels, with sparse reasoning and memory summaries

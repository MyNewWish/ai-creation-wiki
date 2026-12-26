# Gamer (miHoYo): a real-time vision-language-action agent that plays Honkai: Star Rail quests from the screen

> Sources: RainBowLuoCS/Gamer README and repository metadata, collected 2026-12-26; HyperAI超神经 (WeChat), "米哈游开源会打游戏的Agent，Gamer边操作边规划，挑战「崩坏：星穹铁道」长时主线任务", 2026-11-19
> Raw: [gamer-readme](../../raw/ai-game-creation/gamer-readme.md); [2026-11-19-mihoyo-gamer-star-rail-agent](../../raw/ai-game-creation/2026-11-19-mihoyo-gamer-star-rail-agent.md)
> Updated: 2026-12-26

## Overview

**Gamer** comes from miHoYo's Honkai AI R&D team (paper: arXiv 2611.18397). It is a **vision-language-action model that plays games the way a person does**, looking at screen pixels and sending native keyboard and mouse input. One policy handles perception, control, task reasoning and long-term memory.

The test is long, multi-scene quests in **Honkai: Star Rail**, such as a side quest to find a museum's missing exhibits: follow an NPC, question witnesses, collect fragments and return.

**What's released:** the repo (Apache-2.0, 1695 stars at collection) has the paper, the system prompt, the action format and demos. **Streaming-vLLM is marked "coming soon"**, and the linked Hugging Face models are the **GameScaling** checkpoints (0.8B to 27B) from the scaling study, not the Gamer policy. Game footage and names stay the property of their owners.

## The core tension: act in real time, but remember the plot

The game doesn't pause while the model thinks. Reasoning at every step misses the turn at a junction, while acting only on the current frame forgets clues from three scenes ago. Gamer's answers:

- **Sparse reasoning.** Act directly on routine steps, and write out reasoning only at decision points such as an obstacle, a new goal or a failure.
- **Memory summaries.** When a task stage ends, or early context is about to fall out of the window, write down the goals done, the attempts that failed and the remaining plan.
- **Fast control loop.** The model looks at the screen every 200 毫秒 and outputs mouse movement plus **six ~33 ms key groups**, so it acts more finely than it looks.

## How it was trained

1. **Continued pre-training.**
   - **Data:** about 2,400 hours of frame-aligned input logs from VPT, D2E, OpenP2P and Star Rail, mixed 85% / 15% with general multimodal data.
   - **Rebinding:** keys are randomly remapped, so the model learns what each key does rather than memorising one layout.
   - **Repeats:** over 85% of steps just repeat the last one, such as holding forward. These are kept but down-weighted, so starts, stops and turns get learned.
2. **Sparse-reasoning SFT.** About 1,000 hours of Star Rail footage were annotated by GPT-5.6-Luna with decision reasoning, task segments and memory summaries, at operation, subgoal and task level. Those labels are *a model's explanation* of what players did, not what they actually thought.
3. **Online RL (TA-GRPO).** About 1.46万 of its own trajectories, split into memory-linked segments. The **game backend verifies** whether a goal was reached, while the agent itself still sees only pixels and the task.

The main Star Rail model is built on **Qwen3-VL-8B**; there's also a 35B-A3B MoE version.

## Results

| Test | Pre-training only | + instructions, reasoning, memory | + online RL |
|---|---:|---:|---:|
| Unseen side quest (museum), step success | 34.4% | 72.2% | **80.0%** |

- **The biggest gain comes from teaching goals and memory,** not more imitation of button presses.
- **Real-time benchmarks:** the 8B and 35B-A3B models averaged 29.5 and 31.5, versus 17.6 for the best general multimodal model. On the most unfamiliar benchmark, GameWorld, they scored 34.0 and 30.2, **below GPT-5.6-Sol at 44.3**.
- **RL gains are uneven:** a compass minigame went from 50.0% to 95.8%, but a maze dropped from 52.4% to 23.8%.
- **Speed matters for learning, not just playing.** Agents slowed to 0.6 frames per second learned navigation worse: by the time they turned, they'd passed the junction. Streaming-vLLM cut end-to-end action latency on an H200 from about 1.31 seconds to 65 毫秒.
- **Per-step isn't per-quest.** 80.0% step success doesn't mean finishing whole quests at that rate, because one wrong turn compounds.

## Why creators should care

- **Automated playtesting.** An agent that plays from pixels, with verifiable goals from the engine, is the shape of a QA bot for quests and levels. That's the human-free playtest [Grinmoon](../game-design-cases/grinmoon.md) lacked.
- **Design lessons for agent builds.** Reason only at decision points, summarise state before context fills up, and let the engine verify. The same pattern runs through [Context Mode](../ai-coding-agents/context-mode.md) and the long-run checklists in [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md).

## See Also

- [OpenGame](opengame.md)
- [GPT-Ada game-dev lessons](gpt-ada-game-dev-lessons.md)
- [Grinmoon](../game-design-cases/grinmoon.md)
- [Context Mode](../ai-coding-agents/context-mode.md)

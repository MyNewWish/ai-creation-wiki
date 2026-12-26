# 米哈游开源会打游戏的Agent，Gamer边操作边规划，挑战「崩坏：星穹铁道」长时主线任务 (miHoYo open-sources Gamer, a game-playing agent that plans while acting)

> Source: https://mp.weixin.qq.com/s/DyGrxectJvCXRisMT3CCPg
> Collected: 2026-12-26
> Published: 2026-11-19 (WeChat account HyperAI超神经)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Paper: "Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent", arXiv 2611.18397, by miHoYo's Honkai AI R&D team.

## Facts the wiki cites

- One model combines visual perception, keyboard and mouse control, task reasoning and long-term memory: act directly when the goal is clear, reason when the plan needs changing, keep memory summaries for later steps.
- Data: about 2,400 hours of frame-aligned keyboard and mouse trajectories from VPT, D2E, OpenP2P and Honkai: Star Rail for continued pre-training, mixed 85% / 15% with general multimodal data. From about 1.1万 hours of Star Rail footage about 1,000 hours were annotated at two time scales by GPT-5.6-Luna: about 120万 decision-reasoning labels, 6.3万 task segments, 22.3万 memory summaries. The labels are a model's explanation of observable behaviour, not the players' actual thoughts. About 26.1万 operation, 21.1万 subgoal and 23.4万 task-level samples; train/eval split by whole recording before slicing to limit leakage.
- Main Star Rail version is based on Qwen3-VL-8B; it looks at the screen every 200 毫秒 and outputs mouse movement plus six sequential key-state groups.
- Three stages: continued pre-training, supervised fine-tuning, online RL. Rebindable keys are randomly remapped so the model learns key-to-function mapping. Over 85% of action steps repeat the previous one; they are kept but down-weighted. Sparse reasoning: explicit reasoning only at some steps. Online RL collected about 1.46万 autonomous trajectories with TA-GRPO, splitting long trajectories into memory-linked segments; the game backend verifies goals; the agent acts from screen pixels and task context.
- GameScaling: 120 training configurations; with only 50 hours of game data action-prediction error fell on seen and unseen games, but gains plateau quickly on very different games.
- Real-time benchmarks (MCU, ViZDoom, OmniGameArena, GameWorld): the 8B dense and 35B-A3B MoE models averaged 29.5 and 31.5 versus 17.6 for the best general multimodal model; on GameWorld they scored 34.0 and 30.2, below GPT-5.6-Sol at 44.3.
- Unseen Star Rail side quest (museum exhibits), step success: 34.4% after pre-training only, 72.2% with instructions, reasoning and memory, 80.0% after online RL. Minigames after RL: compass 50.0% to 95.8%, maze 52.4% down to 23.8%.
- Slow agents (0.6 frames per second) learned worse on navigation than real-time ones: by the time a turn is made the character has passed the junction.
- Streaming-vLLM: single-query latency 0.53 to 0.08 seconds versus DSCache on Qwen3-VL-8B with no drop on two video benchmarks; on H200 with the 35B-A3B model end-to-end action latency from about 1.31 seconds to 65 毫秒.
- 80.0% step success does not mean finishing a whole quest at that rate; one wrong turn or missed clue compounds.

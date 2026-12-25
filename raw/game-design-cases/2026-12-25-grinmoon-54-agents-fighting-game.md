# 54 个 Claude Opus 5.6 智能体一晚上制作了一款顶级格斗游戏！ (54 Claude Opus 5.6 agents made a top fighting game overnight)

> Source: https://mp.weixin.qq.com/s/15wt0CbYwfKmjOyXV_nbNA
> Collected: 2026-12-25
> Published: 2026-12-25 (WeChat account 森罗集科技)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. It retells the creator Stefan's Reddit post; claims are his and not verified here.

## Facts the wiki cites

- Stefan posted the fighting game Grinmoon on Reddit: by his account 54 Claude Opus 5.6 agents started from a blank Unreal Engine project and built a playable version overnight. Before bed at 5 a.m. he said Alice's face looked bad; by afternoon the head had been remade. A note that the Cat's attacks felt weak led to its whole attack set being replaced.
- Four characters (Alice, the Rabbit, the Hatter, the Cat) and three stages; looks like a moving comic but is 3D models with ink outlines and flat-colour shadows.
- He had tried the idea before with Fable 5.2 and GPT-6.3 Astra; both stalled on motion: in a fighting game players must read wind-up, hit and recovery.
- This time an image model drew the moment of impact, then a video model filled in the motion before and after. Comparing the same kick across five video models: Kling 4.5 Preview had the crispest limbs, Happy Wan Prime was similar but slower, Kling 4.0 added an extra spin. He chose Happy Wan Prime and generated each move six times. NVIDIA's GEM-X extracted skeleton motion from the video; agents then adjusted key poses in Blender and a vision model checked frame by frame.
- Characters, stages and pipeline steps went to different agents; up to seven cloud GPUs at once. After the first version a fresh agent that had not worked on the game played it as a new player and listed twelve problems.
- Thousands of AI-vs-AI test matches; each of the four characters ended near a 50% win rate. No one had yet tried it with a gamepad; two-player play was not human-tested; hit reactions look worse than attacks; some fast moves are still hard to read up close.
- Headline number: 140亿 tokens, mostly agents repeatedly re-reading the project. Image, video, 3D and sound generation cost about US$1200, plus about US$1000 of GPU time; GPU credits were provided by Higgsfield.
- He released a free Windows demo and the workflow files; the game source stays private.

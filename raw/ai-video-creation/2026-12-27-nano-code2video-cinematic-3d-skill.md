# 英伟达放大招，一个 Skill 让 Agent 拍出电影级 3D 视频 (NVIDIA's skill lets agents shoot cinematic 3D video)

> Source: https://mp.weixin.qq.com/s/q6h-yxnhR5kOz_M7CeJk3g
> Collected: 2026-12-27
> Published: 2026-12-27 (WeChat account 极客之家)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers, which the article attributes to NVIDIA's own documentation. GitHub stars for NVlabs/nanolize at collection: 3995.

## Facts the wiki cites

- Benchmark page in the official docs: four briefs (a mechanical pocket-watch close-up, a six-axis robot arm, a forklift follow shot, a steam train at dawn), 17 full runs, each 10 seconds at 960×540, 240 frames, with sound. 15 of the 17 ran with no human intervention, one failed and one needed a human to step in.
- Across the 16 completed runs, each 10-second clip averaged two hours and 1.8 亿 Codex input tokens, about 1800 万 tokens per second of 540p video; 98% were cache hits. Rendering ran on H100 and took under one GPU hour per clip.
- Rally in the Rain recreated the rally demo OpenAI showed with GPT-Ada (a model still unreleased) using 515 agents over 33 hours, 62.8 亿 tokens and 4518 美元; agents built the whole car in Blender from the chassis up, simulated tyre physics, and drew the wipers clearing mud from the windscreen. The comparison with GPT-Ada's demo is the authors' own claim.
- The Last Bowl: 30 seconds, 691 美元, a steaming bowl of wontons.
- The official limitations document reports 126 photorealism checks, none passed. The author's view: the look is clearly 3D-rendered, suited to product demos, explainer animation and title packages, not live-action drama; two hours for a 10-second clip is too slow for commercial output.
- The nanolize rewriting tool: 23 rewritten repositories including requests, click and tqdm, passing all 1318 behaviour checks.

# 蚂蚁开源 Ming-Image 0.2：6B参数登顶 AA文生图开源榜 (Ming-Image-0.2-Design)

> Source: https://mp.weixin.qq.com/s/HjcdBkIpBsmWRzSISBbzTw
> Collected: 2026-12-30
> Published: 2026-12-30 (WeChat account AIGC Studio)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. Metadata collected 2026-12-30: GitHub inclusionAI/Ming-Image 414 stars, MIT; Hugging Face inclusionAI/Ming-Image-0.2-Design license mit, 546 likes, created 2026-11-25; model card lists a companion Ming-Image-0.1-Design-Layer (6B, editable layer decomposition), tag rgba, and states hardware "one CUDA GPU with 80 GiB VRAM (validated configuration)".

## Facts the wiki cites

- Ming-Image-0.2-Design (Ant Group inclusionAI) is a 6B DiT text-to-image model focused on commercial visual design: e-commerce hero images, UI and web mockups, infographics, posters, transparent-background composites, and layouts whose text must be exact. Weights MIT.
- Artificial Analysis AA-Image-T2I v2.1 open-weights board (as of 2026-11-25): 1 Ming-Image-0.2-Design Elo 1095±12 (4,936 samples); 2 H3-Image 1066±14; 3 Qwen-Image-2.1 1049±11; 4 FLUX 3 Image Klein 1040±11; 8 Ming-Image-0.1-Design 1001±9. A 94-point gain over 0.1.
- On the full board including closed models it ranks 25th, 169 Elo behind the top (GPT Image 2.6 Sunburst (max) 1264); Kling Image 4.0 is 7th at 1181; closed Qwen-Image-3.0-Pro is 26th at 1093.
- Settings: BF16, 12 steps, CFG 1.0. Recommended Figma-style structured prompts: describe layers back to front with coordinates, order and colours; quote every string to render exactly once. A prompt enhancer (Ling-3.0-flash-VL or qwen3.8-27B) expands a short brief into layout JSON.
- Resolution: requests snap to internal 1024- or 2048-level aspect buckets; default 2048×2048, 2K examples 2560×1440, 2432×1824, 1664×2496; 1024×1024 for speed; aspect ratio limited to 1:4–4:1.
- Deployment: vLLM-Omni recommended, or the official infer.py; the CLI uses eager attention by default and explicitly choosing sdpa fails at load. Minimum validated configuration is one GPU with at least 80GiB VRAM in BF16; 24GB consumer cards are not supported.
- A Layer model splits flat designs into separate transparent layers for editing and animation. Two official agent skills: Ling UI Design (design to UI code) and Image to Editable PPT.
- Limits: no technical report (architecture, training data, ablations undisclosed; no GenEval/DPG results); showcase images are curated, not blind tests; the AA board lists pricing as "Coming soon" while the repo says MIT, so check the LICENSE before commercial use.

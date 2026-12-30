# 7B参数把多图编辑延迟砍掉6.7倍，阿里Qwen-Image-2.1登顶开源图像榜 (Qwen-Image-2.1)

> Source: https://mp.weixin.qq.com/s/6PYSGiZ9MuoSwdiZ2CWpPg
> Collected: 2026-12-30
> Published: 2026-12-30 (WeChat account AIGC Studio)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. The article summarises the paper arXiv 2612.18943.

## Facts the wiki cites

- Qwen-Image-2.1: one 7B model for text-to-image, single-image editing, multi-image editing and RGBA (transparent) image generation and editing. Architecture: 7B single-stream Causal-MMDiT with a Qwen3-VL-8B vision-language encoder; latent-aligned RGB/RGBA dual VAE; decoupled RGB–RGBA post-training.
- Up to 10 reference images supported (the latency test uses 8 same-resolution references); example merges 6 portraits into one group photo.
- Latency: on H800, 1024×1024, 8 references, 40 steps, end-to-end latency fell from 250.3 seconds (full attention) and 198.9 seconds (non-cached causal) to 37.4 seconds — 6.70× and 5.33×. GEdit English latency fell from 107.99 seconds to 56.12 seconds. For comparison, GPT Image 2 takes 123 seconds per image.
- Trick: text and input-image prefix tokens use a fixed t=0 timestep embedding, so their KV cache is identical across denoising steps and computed once; later steps process only target tokens.
- Scores: Qwen-Image-Bench 60.28 (first among open models; MOSS-Image-SFT 58.07, Qwen-Image-2.0 52.06, closed GPT Image 2 64.69); GenEval transparent 0.89 (previous best 0.79, Qwen-Image-Layered 1.5); TransEdit-Bench English 8.78; MDMR-Bench multi-image editing 86.8, second only to GPT Image 2 at 88.8 (FLUX.2 51.3); GEdit English SC 9.123. LMArena (snapshot of November 2, 2026): first among open models for text-to-image and single-image editing.
- Qualitative: in editing comparisons Nano Banana 2 and Seedream 5.0 Pro changed a girl's expression while Qwen-Image-2.1 preserved it; in transparent generation LayerDiffuse and AlphaVAE could not render the specified text.
- Ablations: without the RGBA anchor TransEdit-Bench fell from 8.78 to 5.36; without RGB reinforcement learning Qwen-Image-Bench fell from 60.28 to 56.46.
- Limits: speed-ups are measured on H800 with 40 steps under a heavy 8-reference load; the paper gives no consumer-GPU timings, so don't assume real-time on a 4090. Transparent editing is zero-shot with no training data or RGBA reward model; swapping VAE encoder or decoder causes slight degradation. Licence is custom (other); read the LICENSE for commercial limits; check VRAM yourself for single-card inference.
- Links: weights on Hugging Face Qwen/Qwen-Image-2.1 and ModelScope; demo Space Qwen/Qwen-Image-2.1; code QwenLM/Qwen-Image-2.1.

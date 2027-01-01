# Qwen-Image-2.1: one 7B open model for text-to-image, multi-image editing and transparent (RGBA) images

> Sources: AIGC Studio (WeChat), "7B参数把多图编辑延迟砍掉6.7倍，阿里Qwen-Image-2.1登顶开源图像榜。", 2026-12-30 (summary of paper arXiv 2612.18943); Qwen/Qwen-Image-2.1 Hugging Face model card and GitHub LICENSE, collected 2026-12-30
> Raw: [2026-12-30-qwen-image-2-1-unified-7b](../../raw/ai-video-creation/2026-12-30-qwen-image-2-1-unified-7b.md); [qwen-image-2-1-card-and-licence-excerpt](../../raw/ai-video-creation/qwen-image-2-1-card-and-licence-excerpt.md)
> Updated: 2027-01-01

## Overview

**Qwen-Image-2.1** (Alibaba Qwen team) puts four image jobs into **one 7B model**:
- text-to-image;
- single-image editing;
- multi-image editing with up to 10 reference images;
- **native transparent (RGBA) images:** generating them, editing transparent layers, and cutting subjects out of photos.

Most open image models are specialists, good at text rendering or portraits or editing. This one aims to be a generalist you can run yourself. At collection the GitHub repo had 2409 stars and the Hugging Face weights 3949 likes.

**Licence: non-commercial.** The weights are under the **Qwen Research License Agreement**, which covers research or evaluation only. Commercial use needs a separate licence from Alibaba's Tongyi Lab. The WeChat article only calls it a "custom licence", so check before using it in client work.

## Why it matters for creators

- **Transparent assets straight from a prompt:** stickers, game sprites, UI elements and product cut-outs with a real alpha channel. Start the prompt with "This is an RGBA image with transparency". In the transparency benchmark it scored **0.89 against the previous best of 0.79**.
- **Multi-reference consistency.** It can merge several people or products into one image, for example 6 portraits into one group photo, and it keeps faces and products intact while editing. On the MDMR-Bench multi-image editing test it scored **86.8, second only to the closed GPT Image 2 (88.8)**. FLUX.2 scored 51.3.
- **Text and design.** It ranks first among open models on Qwen-Image-Bench (60.28) and on the LMArena text-to-image and image-editing boards.

## The speed trick

The text and the input images don't change between denoising steps, so the model computes their attention cache once and reuses it at every step. Only the image being generated is reprocessed. The paper's test used 8 references, 1024×1024 output, 40 steps and an H800 GPU. Latency fell from **250.3 seconds to 37.4 seconds, 6.70× faster**, with no drop in quality scores. For comparison, GPT Image 2 takes 123 seconds per image.

## Caveats

- **Server-GPU numbers.** All timings come from an H800 under a heavy 8-reference load, and the paper gives no consumer-GPU figures. Don't assume it's fast on a 4090 or a 16 GB card; measure VRAM and speed yourself.
- **Transparent editing is zero-shot.** There was no RGBA training data for editing and no RGBA reward model, so its limits are untested.
- **Getting it running:** you need diffusers from GitHub source (`QwenImage21Pipeline`) and transformers 5.17 or newer. There's a demo Space on Hugging Face, and ModelScope mirrors the weights.

## How it compares in this wiki

- [Anima](anima.md) is a small anime-only model that runs on 8 GB. It's also non-commercial, and it reuses the older Qwen-Image VAE.
- The open, commercial-friendly first-frame model in [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md) is Z-Image-Turbo (Apache-2.0).
- For transparent 2D game sprites today, [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md) is an MIT agent workflow.

## See Also

- [Anima](anima.md)
- [dsh-image-gen](dsh-image-gen.md)
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md)
- [NVAI-open](nvai-open.md): bundles Qwen-Image among its image models
- [Agent Sprite Forge](../ai-3d-and-motion/agent-sprite-forge.md)
- [Ming-Image-0.2-Design](ming-image.md): 6B MIT design model with exact text rendering, top open-weights model on Artificial Analysis; needs an 80 GiB GPU
- [OpenDirector](opendirector.md): Apache-2.0 model-neutral video workbench where you and your agent edit the same project (Chat/Canvas, CLI, MCP, local models)
- [Qwen-Image-3.5](qwen-image-3-5.md): Alibaba's hosted successor (API only): hundred-round stable editing, 10 references, RGBA output, from 0.08 yuan per image

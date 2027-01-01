# Ming-Image-0.2-Design (Ant inclusionAI): a 6B MIT model for designs with exact text, top open-weights model on Artificial Analysis

> Sources: AIGC Studio (WeChat), "蚂蚁开源 Ming-Image 0.2：6B参数登顶 AA文生图开源榜…", 2026-12-30; inclusionAI/Ming-Image-0.2-Design Hugging Face model card and GitHub metadata, collected 2026-12-30
> Raw: [2026-12-30-ming-image-0-2-design](../../raw/ai-video-creation/2026-12-30-ming-image-0-2-design.md)
> Updated: 2027-01-01

## Overview

**Ming-Image-0.2-Design** is a **6B text-to-image model with MIT-licensed weights** from Ant Group's inclusionAI. It isn't a general "pretty picture" model. It targets **commercial design work where the text must be exactly right**:
- e-commerce product hero images;
- UI and web mockups;
- infographics and posters;
- interior visualisations;
- composites with transparent backgrounds.

A companion **Layer** model (Ming-Image-0.1-Design-Layer, 6B) splits a flat design into separate transparent layers for editing or animation. Two official agent skills take the output further: **Ling UI Design** turns a design into UI code, and **Image to Editable PPT** turns one into editable slides.

## Where it ranks

| Artificial Analysis open-weights board (as of 2026-11-25) | Elo |
|---|---|
| 1. Ming-Image-0.2-Design | 1095±12 |
| 2. H3-Image (MiniMax) | 1066±14 |
| 3. [Qwen-Image-2.1](qwen-image-2-1.md) | 1049±11 |
| 4. FLUX 3 Image Klein | 1040±11 |
| 8. Ming-Image-0.1-Design | 1001±9 |

**It is #1 among open models, not overall.** On the full board with closed models it ranks **25th**, 169 Elo behind GPT Image 2.6 Sunburst. The gap to H3-Image is 29 points and the confidence intervals don't overlap, so its lead among open models looks real for now. Rankings shift as models are added.

## How to prompt it

- **Use Figma-style structured prompts.** Describe the layers from back to front, with positions, stacking order and colours. Put every piece of text to render in quotes, **exactly once**.
- **Or use a prompt enhancer.** Ling-3.0-flash-VL or qwen3.8-27B can expand a short brief into layout JSON.
- **Settings:** BF16, 12 steps, CFG 1.0.
- **Sizes:** the default is 2048×2048, and 2K presets include 2560×1440 (16:9). Use 1024×1024 for speed. Aspect ratios run from 1:4 to 4:1, and odd sizes snap to the nearest internal preset and are then resized.

## Caveats

- **Hardware: one GPU with 80 GiB of VRAM is the only validated setup.** 24 GB consumer cards aren't supported, so **it won't run on a 16 GB card** without community quantisation, which doesn't exist yet. Deploy with vLLM-Omni or the official `infer.py`. Don't force `sdpa` attention; it fails at load.
- **No technical report.** The architecture, training data and academic benchmarks aren't published. The showcase images are hand-picked, not blind tests.
- **Licence.** The weights and code are MIT, but the leaderboard lists its pricing as "Coming soon". Read the repo's LICENSE before commercial use.

## Compared with other image models here

- **[Qwen-Image-2.1](qwen-image-2-1.md):** ranks lower on this board but does multi-reference editing and native RGBA. Its weights are **non-commercial**.
- **Z-Image-Turbo** (Apache licence, in [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md)): the practical choice for a 16 GB card.

## See Also

- [Qwen-Image-2.1](qwen-image-2-1.md)
- [MiniMax H3](minimax-h3.md)
- [dsh-image-gen](dsh-image-gen.md)
- [Anima](anima.md)
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md)
- [Qwen-Image-3.5](qwen-image-3-5.md): Alibaba's hosted successor (API only): hundred-round stable editing, 10 references, RGBA output, from 0.08 yuan per image

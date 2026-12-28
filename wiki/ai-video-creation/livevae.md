# LiveVAE: a streaming drop-in VAE that speeds up MiniMax H3 (and Wan2.2) video without retraining

> Sources: MeiGen-AI/LiveVAE Hugging Face model card and code repository metadata, collected 2026-12-26; 产品经理逛世界 / closerAI (WeChat), "提速13.4倍还不改模型？…minimaxH3视频生成VAE，终于迎来“流式外挂”", 2026-12-26
> Raw: [livevae-model-card-excerpt](../../raw/ai-video-creation/livevae-model-card-excerpt.md); [2026-12-26-livevae-comfyui-h3-streaming-vae](../../raw/ai-video-creation/2026-12-26-livevae-comfyui-h3-streaming-vae.md)
> Updated: 2026-12-28

## Overview

In local video generation the **VAE**, which encodes frames into latents and decodes them back, is an overlooked bottleneck, especially for long or high-resolution clips. **LiveVAE** (MeiGen-AI, with a paper on arXiv) is a replacement encoder and decoder built on **causal window attention** with a **one-frame K/V cache**. Memory therefore **stays constant however long the video is**.

It's distilled from the original VAE and **keeps its latent space**, so it **drops in without changing or retraining the diffusion model**. Weights exist for the [MiniMax H3](minimax-h3.md) latent space (BF16, and an FP8 variant) and for Wan2.2 TI2V-5B.

The code is Apache-2.0 (54 stars at collection), with weights on Hugging Face since 2026-12-23.

## Claimed gains (MiniMax H3 latent space, one H100)

| Measure | LiveVAE vs official VAE |
|---|---|
| Encoding | 5.2–6.2× faster |
| Decoding | 3.0–3.3× faster |
| End to end with the repo's optimisations | up to 13.4× (the article cites 11.2x at 720p) |
| Memory | 4.4 GB against 8.8 GB at 480p; 14.1 GB at 2160p |
| Resolution | trained at 480p/720p, runs to 2160p without finetuning |

## The trade-off: faster, slightly less fine detail

The model card says so plainly:
- **H3:** PSNR is higher, but **LPIPS, a perceptual-quality measure, is worse** (0.054 against 0.041 at 480p). In text-to-video, VBench-2.0 Human Fidelity (0.784 against 0.830) and Physics (0.781 against 0.802) stay below the official decoder.
- **Wan2.2:** PSNR is 0.5–1.6 dB *below* the official VAE.
- **Hard cases:** dense texture, small text, small faces and fast motion can blur.

So use it for drafts and long or high-resolution runs where speed and memory matter, and consider the official VAE for final shots with faces or text in them. A sharpening alternative for the same latent space, MINIMAXH3 CrispVAE, goes the other way and trades speed for detail.

## Using it

- **Python:** use the reference code (`uv sync`, then `LiveVAE("configs/h3.json")`). For generation, **only the decoder is needed**.
- **Files:** all three models together are 13 GB. `h3/` and `h3_fp8/` are **not interchangeable**, because the FP8 one was trained for specific FP8 layers, so use each with its own config.
- **ComfyUI:** dropping the files into the VAE folder **isn't enough on its own**. The article's author wrote a custom node and an int8 conversion of the FP8 pair (about 1.9G instead of about 3G) for low-VRAM machines, shown in a HYPERFLOWH3 workflow. That node is distributed through the author's paid site, so look for a community node or use the reference code.
- **Long videos gain most.**

## Licence

- **Wan2.2 weights:** Apache-2.0.
- **H3 and H3 FP8 weights:** distilled from MiniMax H3, so they carry the **MiniMax H3 Community License Agreement, including its territorial and use restrictions**. See [MiniMax H3](minimax-h3.md#licence).

## See Also

- [MiniMax H3](minimax-h3.md)
- [FreeVideo](freevideo.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Loxi-Edit](loxi-edit.md): streaming character replacement that also fights VAE latency
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md): Z-Image-Turbo → H3 in Tela (INT4, 4-step AnyFlow2, ~127 s/shot) → CosyVoice2; run jobs one at a time

# Vidu S3 (Shengshu Technology and Tsinghua)

> Sources: shengshu-ai, Vidu-S3 GitHub README and LICENSE, collected 2026-12-19; AIGC Studio, 可以与数字人实时对话了！清华&生数科技开源 Vidu S3, 2026-12-19
> Raw: [vidu-s3-readme](../../raw/ai-video-creation/vidu-s3-readme.md); [2026-12-19-vidu-s3-real-time-avatar-editing-game](../../raw/ai-video-creation/2026-12-19-vidu-s3-real-time-avatar-editing-game.md)
> Updated: 2026-12-22

## Overview

Vidu S3 is a real-time video generation model family from 生数科技 (Shengshu Technology) and Tsinghua University, described in arXiv 2612.05429. It follows Vidu S1 and S2.

Instead of denoising a whole clip offline, it streams video in chunks of about 0.5 s. That lets you interact while it generates.

The released repository (shengshu-ai/Vidu-S3) covers two tasks, each with Pro and Mini backbones plus a refiner:
- **Avatar:** animates a portrait with lip sync and body movement. You talk to it by voice or text, and mid-stream you can ask it to pick up a prop, change clothes or change the background. Reference images can be swapped in during the session.
- **Editing:** transforms a live camera feed or a recorded video in real time from text, one or two reference images, or both. Edits include outfit change, style transfer and subject or background replacement, and the source audio is kept.

The article and paper describe a third variant:
- **Game:** an agent writes and updates game code, and the video model renders low-fidelity RGB gameplay into stylised video.

No Game code is in the repository at collection.

## Architecture

- **One diffusion Transformer for all streams.** Video, audio and text tokens are fused by joint attention. The video branch uses sparse MoE feed-forward layers after its first block; the audio and text branches stay dense.
- **Chunked streaming.** Each ~0.5 s chunk is predicted from:
  - a clean first frame, which persists as the appearance anchor;
  - the visual references;
  - chunk-aligned speech;
  - the segment's caption;
  - a history cache.

  Attention is block-causal with an attention sink and a sliding window.
- **Editing** drops audio conditioning. It uses frame-aligned attention, so each output frame attends only to the source frame at the same time, which preserves the source motion and timing.
- **Causal training.** A bidirectional model is adapted to causal generation with:
  - Hybrid Forcing (a mix of teacher forcing and diffusion forcing);
  - Self-Replay Forcing, which replays a re-noised window of the model's own rollout.

  It is distilled with DMD plus perceptual losses. Upscaling (FastVS2R) uses one DiT pass per chunk, a latent upsampler adapted from LTX-2's, and a one-step refiner.
- **Speed work:**
  - mixed SageAttention and Sparse-Linear Attention;
  - W4A8 quantization of the MoE layers;
  - fused Triton/CUDA kernels and CUDA Graph capture per chunk;
  - tensor parallelism with communication overlapped across GPUs.
- **S3-Director** relays media between the browser client (S3-Studio) and the inference engine (S3-Engine). For Avatar it tracks the character's look across turns and uses an audio model for viewer speech.

| Component | Architecture | Avatar | Editing |
|---|---|---|---|
| Pro backbone | MoE | 132.8B total, 23.6B active | 125.0B total, 15.8B active |
| Mini backbone | Dense | 19.2B | 12.8B |
| Refiner | Dense | 12.9B | 6.5B |

## Results reported in the paper (via the article)

- **S3-Bench-Avatar:** first on Overall in all seven tasks. Speech-driven score 4.601 against 4.478 for S2-Avatar. 76.2% overall user preference over S2-Avatar, and 90.5% preference for first-frame consistency.
- **Public lip-sync benchmarks:**
  - MoChaBench: Sync-C 6.6674 against 6.4090 for the comparison model;
  - THEval MoCha-152: Overall 0.8573, but Naturalness only 0.6913 and Head motion dynamics 0.3268;
  - GroundedInter Full-step: 56.93% against LongCat's 22.06%.
- **Weakest interactions:** walking into a new background (3.382, Follow 0.304) and changing clothes mid-stream (3.215, Stab 0.520). Gradual transitions are the stated future work.
- **Data problems:** hand-held object edits can distort hands, hairstyle references leak identity, and characters that appear mid-game lack clothing information.

## Running it

- **Hardware:**
  - The browser Studio needs 8 NVIDIA GPUs for the bundled configs, ≥32 GB VRAM each recommended.
  - The offline CLI needs 4 NVIDIA GPUs.
  - Either way, 70–150 GB of disk.
- **Software:** Python 3.14 on Linux with PyTorch 2.11.0+cu130 and CUDA 13.0, plus prebuilt SageAttention and FlashAttention wheels.
- **Accounts:**
  - Hugging Face, with access to GensPI/Vidu-S3 and the T5Gemma terms accepted;
  - for Studio, a DashScope API key from Alibaba Cloud Model Studio.
- **CLI:** `run_avatar.sh` (portrait, audio, caption or timed prompt timeline; duration in 0.5 s steps) and `run_editing.sh` (source video, prompt, up to two reference images). Prompt-writing agent skills are bundled for both.
- **Hosted:** Vidu Stream and a hosted API are the alternatives to self-hosting.
- **One GPU:** [LocAvatar](locavatar.md) ports the Avatar Mini model, quantized to INT4, to a single-GPU C++/CUDA engine.

> **Status: Disputed**
> The article says one 130B MoE base serves all three variants and runs real-time 1080p on consumer GPUs. The README lists separate backbones (Avatar Pro 132.8B total and 23.6B active, Editing Pro 125.0B and 15.8B active, plus dense Mini models). It says 1080p streams on multiple consumer GPUs, and its bundled Studio configs use 8 NVIDIA GPUs. The article itself warns that 「消费级GPU实时1080p」 does not mean 「单张4090可跑」, and the paper gives no frame rate, step count or GPU model. Prefer the README figures.

## Licence

The licence is the Vidu S3 Community Model License Agreement (dated December 6, 2026). It is not an OSI open-source licence:
- **Territory:** use, modification, distribution and commercial use are allowed worldwide except the European Union, the United Kingdom, the United States, and the Republic of Korea, unless Shengshu grants separate written permission.
- **Revenue cap:** above USD 1,000,000 of annual gross revenue from Vidu S3 products, you must notify Shengshu and get written authorization.
- **Attribution:** commercial products must show "Vidu S3" in their UI.
- **Outputs:** they may not be used to train or distill other models.
- **Acceptable use policy:** it bans abuse, harassment, discrimination and violent content.

## See Also

- [LocAvatar (locraftapp)](locavatar.md), a local single-GPU engine built on Vidu S3 Avatar Mini INT4
- [Ming Voice](../speech-and-voice/ming-voice.md), real-time local voice interaction without video
- [MiniMax H3 (video model)](minimax-h3.md), an open-weight offline video model
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Five open-source digital humans](open-source-digital-humans.md): open-source alternatives for real-time avatars

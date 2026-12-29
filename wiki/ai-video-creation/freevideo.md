# FreeVideo (FlashML-org/FreeVideo)

> Sources: FlashML-org, FreeVideo GitHub README and repository metadata, collected 2026-12-10
> Raw: [freevideo-readme](../../raw/ai-video-creation/freevideo-readme.md)
> Updated: 2026-12-29

## Overview

FreeVideo (FlashML-org/FreeVideo, Apache-2.0 code, Python) is a **local inference engine for MiniMax H3 on consumer GPUs**. It runs H3 in as little as 8 GB of VRAM and 16 GB of RAM, on NVIDIA cards with compute capability 8.0 or higher (RTX 30 series and newer). Apple silicon Macs get a preview. It is built on OpenVDN's 8-step VDN-H3 model, which uses Video DeltaNet hybrid attention, and runs as a **ComfyUI plugin**. It was open-sourced 2026-10-02; as of collection it had 6182 stars.

## How it works

- **Hardware-adaptive execution.**
  - It picks the weight format per GPU: int8 on GeForce RTX 30/40/50 and other Ampere cards, FP8 on newer workstation and datacenter cards.
  - It probes which attention kernels are available.
- **Low memory use.** Weight streaming, asynchronous prefetching and chunked computation keep peak memory low.
- **Inputs.** Text prompts, first and last frames, and image, video or audio references. Community MiniMax H3 LoRAs work too.
- **ComfyUI workspace.** Supports two-pass sampling, batch generation and history. Videos carry their workflow, so dropping one onto the ComfyUI canvas restores its prompt, seed and settings.
- **One-click launchers** for Windows, macOS and Linux set up ComfyUI and the models, with offline install packages. On Linux, `freevideo server --listen 0.0.0.0` serves it on your network.

## Release highlights

- v0.2.0 (2026-10-05): four quality levels, Light / Medium / High / Max.
- v0.3.0 (2026-10-07): int8 model. An RTX 3090 makes a 5-second video about 2.3x faster.
- v0.4.0 (2026-10-13): AI agents such as Claude Code or Codex can make videos on their own; minute-long videos; a timeline editing view.
- v0.5.0 (2026-11-10): H3 Image, with pictures up to 16 MP from 8 GB of VRAM.

## Licence

The code is Apache-2.0. The **model weights** fall under the MiniMax H3 Community License, so check the model terms before use; see [MiniMax H3](minimax-h3.md). Research use should cite the Video DeltaNet paper (arXiv 2609.20744).

## See Also

- [MiniMax H3](minimax-h3.md)
- [IV Studio](iv-studio.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [LiveVAE](livevae.md): streaming drop-in VAE for MiniMax H3 / Wan2.2, constant memory on long clips
- [Agnes Video Generator](agnes-video-generator.md): MIT self-hosted pipeline on free Agnes cloud models when you have no GPU
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md): Z-Image-Turbo → H3 in Tela (INT4, 4-step AnyFlow2, ~127 s/shot) → CosyVoice2; run jobs one at a time
- [MAGI-2-ComfyUI](magi-2-comfyui.md): run the 482B MAGI-2 audio-video model locally at ~8 GiB VRAM by NVMe expert streaming (non-commercial licence)

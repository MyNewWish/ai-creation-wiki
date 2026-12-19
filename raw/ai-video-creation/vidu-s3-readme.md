# Vidu S3 (shengshu-ai/Vidu-S3) — README and licence excerpt

> Source: https://github.com/shengshu-ai/Vidu-S3 (README.md and LICENSE at commit c03189aacaf4aed85d3cb26ef35ddae150c3086f, committed 2026-12-10)
> Collected: 2026-12-19
> Published: Unknown

> **Note:** The repository is under the custom Vidu S3 Community Model License Agreement (Beijing Shengshu Technology Co., Ltd.), not a permissive open-source licence, so this file keeps an excerpt of facts, paraphrased, with names and numbers verbatim. Star count not collected.

## README facts

- Vidu S3 ships two tasks, **Avatar** and **Editing**, each with Pro and Mini backbones and a task-specific refiner.
  - Avatar animates a portrait with lip sync and body movement; you can talk to the character or ask it to pick up a prop while it speaks.
  - Editing transforms live camera feeds or recorded videos in real time from text prompts, reference images, or both.
  - "Real-time 1080p": Avatar and Editing can stream 1080p video on multiple consumer GPUs (inference setup in the technical report, arXiv 2612.05429).
- Repository contents: inference code, a direction service, a browser client, example configs and sample inputs for Avatar and Editing; checkpoints are fetched separately from Hugging Face (GensPI/Vidu-S3). No Game variant code is in the repository.
- Components: S3-Director (real-time direction and media relay; for Avatar it tracks the character's visual baseline across turns and uses an audio model to process viewer speech); S3-Engine (video inference and H.264 streaming engine for Pro/Mini backbones and refiners); S3-Studio (browser client).
- Parameters: Pro backbone MoE — Avatar 132.8B total, 23.6B active; Editing 125.0B total, 15.8B active. Mini backbone dense — Avatar 19.2B, Editing 12.8B. Refiner dense — Avatar 12.9B, Editing 6.5B.
- Hardware: Studio needs 8 NVIDIA GPUs for the bundled configs (≥32 GB VRAM each recommended) and a DashScope API key (Alibaba Cloud Model Studio) plus a browser with WebCodecs H.264; the offline CLI needs 4 NVIDIA GPUs. 70–150 GB disk for the selected model on first use.
- Install: Python 3.14 on a Linux GPU server, PyTorch 2.11.0+cu130, CUDA 13.0, prebuilt SageAttention and FlashAttention wheels. Hugging Face login with access to the weights and acceptance of the T5Gemma terms. Four quantized models (Avatar/Editing × mini/pro); shared components include Wan2.2 VAE and wav2vec2.
- CLI: `scripts/run_avatar.sh` takes a portrait, driving audio and a caption or prompt timeline; duration in half-second increments, default 60 seconds; a reference timeline can swap up to three reference images per 0.5-second chunk. `scripts/run_editing.sh` takes a source video, an edit prompt and one or two reference images (`<Image1>`, `<Image2>`). Prompt-writing agent skills are bundled for both tasks.
- Optional content-safety moderation config for self-hosted live streams.
- Earlier papers: Vidu S1 (arXiv 2607.03118) and Vidu S2 (arXiv 2609.11638).

## Licence facts (Vidu S3 Community Model License Agreement)

- Release/licence date: December 6, 2026.
- Grants use, modification, distribution and commercial use, but only in the "Applicable Territory": worldwide except the Excluded Territories — the European Union, the United Kingdom, the United States, and the Republic of Korea — unless separately authorised in writing.
- Annual Revenue Threshold: annual gross revenue exceeding USD 1,000,000 from products using Vidu S3 or derivatives requires notifying the licensor and obtaining separate written authorization.
- Commercial products must prominently display "Vidu S3" in the UI; "Powered by Vidu S3" attribution encouraged.
- Outputs may not be used to train, fine-tune or distill any AI model other than Vidu S3 and its derivatives.
- Exhibit A Acceptable Use Policy bans, among others, abuse of minors, harassment, discrimination and violence.

# alisson-anjos/MAGI-2-ComfyUI — README and setup-guide excerpt

> Source: https://github.com/alisson-anjos/MAGI-2-ComfyUI (README.md, SETUP_GUIDE.md, LICENSE)
> Collected: 2026-12-29
> Published: repository created 2026-12-28; last push 2026-12-29

> **Note:** The repository's LICENSE file is the MAGI Model Community License Agreement v1.0 (Sand AI), which restricts Commercial Use (a separate written commercial licence is required) — not a permissive licence, so this is an excerpt of facts the wiki cites. GitHub metadata at collection: 65 stars, licence NOASSERTION. Hugging Face repo Alissonerdx/MAGI-2-ComfyUI: 81 likes, created 2026-12-28.

## Facts the wiki cites

- ComfyUI custom nodes for running Sand AI's 482B MAGI-2 audio-video diffusion transformer and the Qwen3.5-27B text encoder on consumer GPUs, quantised to QTIP 2-bit (127.84 GiB, recommended) or W4A8; BF16 original is 965 GB (QTIP 2-bit is 7.03× smaller).
- All options run on 8–32 GB VRAM via streaming (Linux O_DIRECT / Windows FILE_FLAG_NO_BUFFERING); add ~20 GB for the Qwen3.5-27B W4A8 text encoder and VAEs, downloaded by download_models.py.
- Quant options: QTIP 2-bit ~128 GB (default, recommended, verified with 4–6 step DMD2 LoRAs); lf-2bit ~134–150 GB; lf-24bit ~249–265 GB (near-lossless); W4A8 int ~256 GB (max fidelity, slower). lf-ternary (1.60 bpw) deprecated after showing chromatic/rainbow banding.
- Minimum with vram_cache_gb=0: ~8–10 GiB peak VRAM, works on 12 / 16 / 24 / 32 GB GPUs.
- Self-contained model code; transformers 5.17 or newer. Text encoder runs at 0.90 GiB VRAM in W4A8 (down from 49.30 GiB BF16).
- Multi-prompt batching reads the model from SSD once per step for all clips: batch=4 at 16 GB zero-cache took 92.1s total (23.0s/clip, 3.83×/clip) at 7.86 GiB peak VRAM.
- Zero-copy 12-thread direct NVMe streaming at 5.10 GiB/s; Triton grouped MoE 18.72× faster; attention backends Default / Flash H8 / SageAttention; cache_mode Off / Fast / Turbo.
- Nodes support text-to-video, image-to-video first frame, reference-to-video (image, video, audio references), joint video + 44.1 kHz stereo audio, and 4–6 step DMD2 distillation LoRAs.
- Same-seed comparison at 640×352, 5.0s, 16 steps on a simulated 32 GB VRAM + 128 GB RAM PC: W4A8 11m34s (43.3s/step, 66.9 GiB VRAM) vs QTIP 2-bit 4m20s (13.9s/step, 24.5 GiB VRAM, 98.5 GiB RAM).
- Setup guide: 12–16 GB VRAM + 32–64 GB RAM → qtip_2bit_sharded, ram_gb 16–36, vram_preset Auto (Detect GPU), keep direct_io and prefetch on. With 24–32 GB VRAM + 256 GB RAM, steps 2+ run 100% from RAM with zero SSD reads.
- Licence: commercial use requires a separate written commercial licence agreement with Sand AI.

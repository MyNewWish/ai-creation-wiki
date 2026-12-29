# 卧超了！8G显存直接跑MAGI-2，简直神了！ (MAGI-2 on an 8 GB card)

> Source: https://mp.weixin.qq.com/s/9YjkCiBNQDwQR5R1sV0igw
> Collected: 2026-12-29
> Published: 2026-12-29 (WeChat account 动画大丸家)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. A closing promotion for a third-party cloud platform is omitted.

## Facts the wiki cites

- A community ComfyUI node runs MAGI-2: weights compressed to about 128GB, zero-cache peak VRAM 7.86GB, so an ordinary 8 GB card can run it; the original weights are 965GB.
- Three tricks: split the 36-layer MoE into expert blocks under 1MB each; stream them from a fast NVMe drive with 12 threads, micro-batching into VRAM and unloading after use; low-VRAM presets with Flash Attention / SageAttention and Fast / Turbo caches.
- Requirements: a GPU with at least 8 GB (RTX 3060 / 4060 / 5060 recommended); a fast NVMe SSD with at least 160G free; a Python environment with transformers 5.17 or newer.
- Steps: install the node (model code included), run `python download_models.py` (default QTIP 2-bit shards about 128GiB plus encoder and VAE; use --dry-run to preview and --dir to target another NVMe drive); load the t2v_low_vram workflow; validate at 640×352, 5 seconds, 16 steps; pick the 8-12GB preset; switch attention to Flash H8 or SageAttention; turn on Fast or Turbo cache; the t2v_multi_prompt_batch workflow runs 4 prompts per disk read, about 3.83 倍 faster per clip without extra VRAM.
- Windows: add the weights folder to Windows Defender exclusions, otherwise scanning the small shards halves read speed.
- Community samples include 12-second multi-shot clips, multi-reference consistency and batch output, with native audio-video sync and 44.1kHz stereo.
- Expectations: low-VRAM MAGI-2 is about working, not speed; in zero-cache mode disk speed limits it. Start with short clips. Keep at least 150GB on pure NVMe, never a hard disk or slow old SSD. Lower-bit progressive quantisation (1/2/4-bit) is in progress.
- Licence: MAGI Model Community License, non-commercial only; commercial work needs a separate licence.

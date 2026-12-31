# MAGI-2-ComfyUI: running the 482B MAGI-2 audio-video model on an 8–16 GB GPU by streaming experts from NVMe

> Sources: alisson-anjos/MAGI-2-ComfyUI GitHub README, setup guide and licence, collected 2026-12-29; 动画大丸家 (WeChat), "卧超了！8G显存直接跑MAGI-2，简直神了！", 2026-12-29
> Raw: [magi-2-comfyui-readme-excerpt](../../raw/ai-video-creation/magi-2-comfyui-readme-excerpt.md); [2026-12-29-magi-2-8gb-vram-comfyui](../../raw/ai-video-creation/2026-12-29-magi-2-8gb-vram-comfyui.md)
> Updated: 2026-12-31

## Overview

**MAGI-2** (Sand AI) is a 482B mixture-of-experts model that generates **video and 44.1 kHz stereo audio together**. Its BF16 weights are 965 GB. **MAGI-2-ComfyUI** (alisson-anjos, created 2026-12-28) is a set of community ComfyUI nodes that run it on consumer GPUs. They don't need more VRAM; **they move data more cleverly**:
1. **Split.** The MoE is broken into tiny expert blocks, each under 1MB.
2. **Stream.** A fast NVMe drive feeds the blocks in, with 12-thread direct reads at 5.10 GiB/s. Each block is loaded into VRAM on demand and dropped right after use.
3. **Compress.** The default **QTIP 2-bit** weights are 127.84 GiB, 7.03× smaller than BF16. Low-VRAM presets, Flash H8 or SageAttention attention, and Fast or Turbo caching do the rest.

The result is **~8–10 GiB peak VRAM with no cache**, so it works on 12, 16, 24 and 32 GB cards. A WeChat article reports a 7.86 GiB peak. The Qwen3.5-27B text encoder runs in 0.90 GiB of VRAM.

The nodes cover:
- text-to-video and image-to-video;
- **reference-to-video** from image, video or audio references;
- **4–6 step DMD2 distillation LoRAs** for speed;
- **multi-prompt batching:** one disk read per step serves up to 16 clips.

## What you need

- **GPU:** 8 GB or more. The article suggests an RTX 3060, 4060 or 5060.
- **A fast NVMe SSD with 150–160 GB free.** That covers the 128 GB of weights plus about 20 GB for the text encoder and VAEs. **Never use a hard disk or a slow old SSD.**
- **RAM matters as much as VRAM.** More RAM means fewer SSD reads.

| Your hardware | Setup guide's settings |
|---|---|
| 12–16 GB VRAM + 32–64 GB RAM | `qtip_2bit_sharded`, `ram_gb` 16–36, preset Auto, keep `direct_io` and `prefetch` on |
| 24–32 GB VRAM + 256 GB RAM | Steps 2+ run entirely from RAM, with zero SSD reads |

- **Windows:** add the weights folder to Windows Defender's exclusions. Otherwise it scans the small shards during streaming and **read speed halves**.
- **Software:** `transformers` 5.17 or newer. The model code ships inside the node.

## Getting started

1. Install the node, then run `python download_models.py`. Add `--dry-run` to preview the downloads and `--dir` to put them on another NVMe drive.
2. Load the `t2v_low_vram` workflow and validate at **640×352, 5 seconds, 16 steps**.
3. Choose the 8-12GB preset, set attention to Flash H8 or SageAttention, and turn the cache to Fast or Turbo.
4. **For throughput,** use `t2v_multi_prompt_batch`. In the README's test, **4 clips at 16 GB with no cache took 92.1s in total (23.0s per clip, 3.83× faster per clip)** at a 7.86 GiB peak.

## Speed and quality expectations

- **"It works", not "it's fast".** With no cache, disk speed is the bottleneck. Start with short clips, then raise length and resolution.
- **Big-machine reference.** On a simulated 32 GB VRAM + 128 GB RAM PC, at 640×352, 5 s and 16 steps, QTIP 2-bit took **4m20s** against **11m34s** for W4A8. W4A8 is sharper, but it takes ~256 GB of disk and is slower.
- **Avoid the 1.60 bpw "ternary" build.** It was deprecated after it showed rainbow banding on complex scenes.

## Licence: non-commercial

The weights and the repository's LICENSE fall under the **MAGI Model Community License Agreement**. **Commercial use, including using the outputs in business, needs a separate written licence from Sand AI.** Personal experiments, learning and testing are fine. For paid work, compare commercially licensed local options in [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md). Even there, check the MiniMax H3 terms.

## See Also

- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md)
- [FreeVideo](freevideo.md): MiniMax H3 in 8 GB of VRAM
- [IV Studio](iv-studio.md): adds MAGI-2 as a hosted provider
- [OpenTV](opentv.md): MAGI-2 among its paid presets
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [OpenDirector](opendirector.md): Apache-2.0 model-neutral video workbench where you and your agent edit the same project (Chat/Canvas, CLI, MCP, local models)

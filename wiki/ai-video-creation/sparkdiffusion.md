# SparkDiffusion (Alibaba): sparse attention + few-step distillation + FP8 for up to 265× faster Wan video, plus SparkStreamer

> Sources: AlibabaResearch, SparkDiffusion GitHub README and repository metadata, collected 2026-12-24; yes Agent AI (WeChat), "视频生成提速265倍！开源神器SparkDiffusion", 2026-12-23
> Raw: [sparkdiffusion-readme](../../raw/ai-video-creation/sparkdiffusion-readme.md); [2026-12-23-sparkdiffusion-265x-video-generation](../../raw/ai-video-creation/2026-12-23-sparkdiffusion-265x-video-generation.md)
> Updated: 2026-12-24

## Overview

SparkDiffusion (AlibabaResearch/SparkDiffusion, **Apache-2.0**) is an **acceleration framework** for video diffusion transformers (DiTs). It is not a new model. It takes **Wan 2.1 and Wan 2.2** (text- and image-to-video) and stacks three techniques:
- **RoLa sparse low-rank attention**, which skips 90–97% of the attention work;
- **CrossDistill few-step distillation**, which cuts about 50 sampling steps to 3–4;
- **FP8 quantisation** with custom kernels.

The README claims **200×+ end-to-end** speedups over the dense multi-step baseline, and its paper title says **up to 265×** on a single GPU. The WeChat post puts it concretely: a 5-second clip goes from about an hour of waiting to 1.3 秒 on one RTX 5090. It credits Alibaba with Tsinghua and Peking University.

**Status at collection:** 486 stars. GitHub reset the count when the repo was made private for clean-up and reopened on 2026-12-17. Weights are in the `alibabagroup/sparkdiffusion` Hugging Face collection, and the four techniques each have an arXiv paper.

## The high-sparsity trap

This is the paper's central lesson, and the post's headline:
- **Loss lies at high sparsity.** Pushing sparsity from 90% to 97% leaves about 3% of the attention compute. Training loss **keeps falling**, but the videos fall apart, with broken figures and warped backgrounds.
- **More data or training doesn't fix it.** The team's fix was **staged sparsity warm-up**: raise sparsity gradually through training instead of all at once.
- **The result:** quality the post describes as nearly indistinguishable from the dense baseline.

The broader point for anyone tuning video models: at high sparsity, **loss is not a quality signal**, so judge by watching the output. This matches the rule of judging the actual render in [3d-builder](../ai-3d-and-motion/3d-builder.md) and the agent-eval advice to [check outcomes, not claims](../ai-coding-agents/agent-eval-techniques.md).

## Released checkpoints

| Checkpoint | Resolution | Sparsity | Steps |
|---|---|---|---|
| SparkWan2.1-T2V-1.3B / 14B | 480P | 0.90 | 4 |
| SparkWan2.1-T2V-14B | 720P | 0.97 | 4 |
| SparkWan2.1-T2V-14B (3-step) | 720P | 0.95 | 3 |
| SparkWan2.1-I2V-14B | 720P | 0.97 | 4 |
| SparkWan2.2-T2V-14B | 480P | 0.95 | 4 |
| SparkStreamer-H3-33B (FP8) | 768P (1344x768, stereo audio) | 0.90 | 4 per chunk |

At inference, the `topk` keep ratio sets sparsity: 0.1, 0.05 and 0.03 mean 90%, 95% and 97%. Use `fp8` on GPUs with FP8 tensor cores and `bf16` otherwise. The repo also includes training: sparse fine-tuning and distillation launchers for Wan.

## SparkStreamer: streaming video with sound

SparkStreamer applies the same ideas to **[MiniMax H3](minimax-h3.md) 33B**. It turns H3 into a **chunk-by-chunk generator of video with stereo audio**, conditioned on text, a first frame and a **camera trajectory**, with 4 denoising steps per chunk. Each chunk sees only earlier chunks, so long clips stream out as they're made.

It is trained through a seven-stage curriculum ending in MXFP8 quantisation-aware training, and served as a **vLLM-Omni plugin**. Measured timings from its README:

| Setup | Clip | End to end |
|---|---|---|
| 4× H800, Stage 7 | 20 s (481 frames) | ~34.5 s |
| 4× RTX 5090, Stage 5 | 20 s | 96.62 s |
| 1× RTX 5090 (32 GiB), Stage 5 | 6.6 s (158 frames) | 126.7 s |

**Licence catch:** SparkStreamer is a set of LoRA/RoLA adapters. The H3 base isn't included, and both are under the **MiniMax H3 Community License**, which is not Apache-2.0 and includes usage restrictions. Check it before commercial use.

## Using it

- **Requirements:** Linux, a CUDA GPU, Python 3.10+, a CUDA-matched PyTorch, Triton and `flash-attn`. You download the native Wan assets and the Spark checkpoint separately. As the post says, it is **not plug-and-play**.
- **ComfyUI:** community nodes exist.
  - **ComfyUI-SparkDiffusion** was tested on an RTX 5090 under WSL2, with an experimental Windows-native backend.
  - **ComfyUI-SparkStreamer** takes a first frame, a prompt and a camera path, and returns video plus stereo audio. It needs a multi-GPU machine and was tested on 8× A100.
- **Benchmarking tip:** run `NUM_SAMPLES=3` and read the `after warmup` timings. The first sample includes compilation.

## Where it fits

- A speed layer under the Wan-based and H3-based tools in this topic, such as the canvases and drama pipelines listed in [AI video creation tools compared](ai-video-creation-tools-compared.md). Faster drafts change how many takes a creator can afford.
- **[ComfyTV](comfytv.md)** and other ComfyUI front ends can reach it through the community nodes.

## See Also

- [MiniMax H3](minimax-h3.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [ComfyTV](comfytv.md)
- [Testing AI agents: 15 eval techniques](../ai-coding-agents/agent-eval-techniques.md)

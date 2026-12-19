# 可以与数字人实时对话了！清华&生数科技开源 Vidu S3，消费级 GPU 上实时输出 1080p 视频。

> Source: https://mp.weixin.qq.com/s/AIHweCHg7dGJ_dCQ5XiYww (WeChat article by AIGC Studio)
> Collected: 2026-12-19
> Published: 2026-12-19

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- Tsinghua University's School of Life Sciences and 生数科技 (Shengshu) released Vidu S3, a model family for character interaction, video editing and code-driven games. The article says three variants share one 130B参数 MoE diffusion Transformer base, all outputting real-time 1080p on consumer GPUs, with synchronised left/right-eye views for spatial interaction.
- Variants: Vidu S3-Avatar (speech, text instructions and visual references; mid-stream requests like picking up objects, changing clothes, changing background); Vidu S3-Editing (live outfit change, style transfer, background and subject replacement, local edits and VFX on a video stream, keeping source audio); Vidu S3-Game (an agent writes and updates game code; the video model renders low-fidelity RGB frames into high-fidelity stylised video).
- Weights on Hugging Face from 12月7日, code open-sourced at the same time. Links: arXiv 2612.05429, github.com/shengshu-ai/Vidu-S3, huggingface.co/GensPI/Vidu-S3, vidu.com/vidu-stream.
- Problem framed: offline video generation denoises dozens of steps and outputs the whole clip, with no interaction mid-generation, and a generated character's motion and look are fixed.
- Method: video, audio and text tokens projected and fused by joint attention; first video block dense FFN, later blocks sparse MoE FFN; audio and text branches dense. Chunked streaming: Avatar generates chunks of about 0.5秒, grouped into segments sharing a caption; an autoregressive velocity predictor conditioned on a clean first frame, visual references, chunk-aligned speech, segment text and history cache; block-causal attention with attention sink and sliding window. Editing drops audio conditioning, uses M-RoPE and frame-aligned attention so each target frame attends only to the source frame at the same time index.
- Causal training: Hybrid Forcing (mixing Teacher Forcing and Diffusion Forcing) and Self-Replay Forcing (SRF: gradient-free rollout, re-noise a window, replay through a differentiable block-causal pass with detached earlier KV). Supervision by DMD plus LPIPS/DINOv2 perceptual losses. FastVS2R upscaling: one bidirectional DiT pass per refinement chunk, a latent upsampler adapted from the LTX-2 upsampler, a one-step refiner at fixed noise level.
- Engineering for consumer GPUs: per-layer mix of SageAttention and Sparse-Linear Attention; W4A8 quantization of MoE linear layers with SmoothQuant calibration and grouped GEMM kernels; fused Triton/CUDA kernels and CUDA Graph capture per chunk; tensor parallelism plus token splitting across GPUs with communication overlapped. Editing uses a whole-network CUDA Graph.
- The paper does not disclose final frame rate, exact denoising steps or the GPU model.
- Results: on S3-Bench-Avatar first on Overall in all seven tasks; speech-driven 4.601 vs S2-Avatar 4.478; six interaction tasks 3.215–3.888 vs 2.713–3.216; overall user preference 76.2% for S3 over S2-Avatar; first-frame consistency preference 90.5%, mid-stream modification 66.7%.
- Public benchmarks: MoChaBench (142 paired clips) Sync-C 6.6674 vs 6.4090, Sync-D 7.9544 vs 8.1481; THEval MoCha-152 Overall 0.8573, Synchronization 0.9707, Video quality 0.9475, Naturalness 0.6913, Head motion dynamics 0.3268; GroundedInter Full-step 56.93% vs LongCat 22.06%; HOIVG Sync-C 8.866 vs TaoMate-R1 6.680.
- Game: better texture, lighting and stylisation than Invoker-Render and StreamRender-H3 on the same low-fidelity input; top Overall on RefVIE-Bench and TryAny-Bench; human ratings above seven baselines on S3-Bench-Game.
- Weak spots: walking into a new background (3.382, Follow 0.304) and mid-stream clothing change (3.215, Stab 0.520) score lowest; hand-held object edits distort hands; hairstyle references leak identity; characters appearing mid-game lack clothing info.
- Article's caution: 「消费级GPU实时1080p」 cannot be read as 「单张4090可跑」; measure the quantized version's VRAM and frame rate yourself.

# Haru-4B开源：边听边说的全双工语音模型，支持160多种语言，MacBook 延迟仅 65 毫秒

> Source: https://mp.weixin.qq.com/s/O6MXQ349fOCLVRoxSP91vw (WeChat article by 魔搭ModelScope社区)
> Collected: 2026-12-14
> Published: 2026-11-16

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English. Read the original at the source link above.

## Release

- Higurashi AI open-sourced Haru-4B, a 4B-parameter full-duplex spoken-dialogue foundation model: listens and speaks at once, can reply before the user finishes.
- Learned backchannels, interruptions and turn-taking from 40M hours (4,000 万小时) of real speech, 160+ languages; no LLM/TTS-synthesised turn-based dialogues.
- ~65 ms end-to-end latency on a MacBook; persona, style and voice set by text prompt plus reference audio.
- Weights: Haru-4B pretrained base; FastDialogueSidon (separation/restoration turning mono mixed-conversation recordings into time-aligned full-duplex streams; produced Haru's training data).
- No licence or quality benchmarks beyond latency stated.

## Architecture

- Built on Qwen3.5-4B; one LM handles input and output speech.
- Three synced streams (user audio, model audio, model text); embeddings added element-wise into the shared LM instead of token interleaving; claimed to cut context length to a third and keep text continuous.
- 64-dim continuous acoustic latents at 7.5Hz (~133 ms per token) instead of discrete RVQ codebook tokens; fewer sequential LM steps.
- Lightweight MLP head generates acoustic tokens from LM hidden states (next-latent diffusion); trained with Flow Matching then MeanFlow distillation; one sampling step per token, no iterative flow sampling or extra acoustic Transformer.
- Chunk-level text alignment: text chunks, then padding and a dedicated end-of-padding token predicting when to speak; bridges text/audio time resolutions, reduces forgetting.
- 7.5 autoregressive audio steps per second at inference.

## Training

- 40M+ hours, 160+ languages, nine major. LLM dialogue and TTS speech excluded on purpose; real recordings carry interruptions, hesitation, backchannels, overlap.
- Stage 1 (mono): ASR; speech and text continuation; text-only rehearsal against forgetting.
- Stage 2 (full duplex): 13M+ hours (1300 万小时) of separated conversations, samples up to 60 min; each sample gets a generated persona prompt plus same-speaker reference audio.
- Custom Triton kernels for preprocessing (codec, Sidon, FastDialogueSidon). 256 NVIDIA B200 GPUs, ~8 days, Megatron-LM.

## Latency (Apple M1 Max MacBook, native Swift app, custom Metal kernels, int8)

| Stage | Latency |
|---|---|
| Input (mic → app) | 5.3 ± 0.0 ms |
| One model step | 34.2 ± 0.5 ms |
| Socket and hand-off | 4.1 ± 0.3 ms |
| Output wait (15 ms margin + scheduling) | 13.3 ± 1.5 ms |
| Output (app → headphones) | 8.1 ± 0.2 ms |
| Total (p50) | 65.2 ± 1.5 ms |

Includes wired mic/headphone I/O; excludes audio framing (up to 133 ms extra at 7.5Hz). NVIDIA B300 via vLLM-Omni: encode + decode + one LM step ~15 ms.

## Running it

Same weights for three implementations:

- PyTorch: NVIDIA GPU ~12 GB VRAM. `python -m haru.server --model ./higurashi-ai/Haru-4B --device cuda --port 8998`; browser: allow mic, pick persona, upload reference voice.
- MLX: Apple Silicon, macOS 13+, 16 GB+ RAM recommended, Python 3.10+, Command Line Tools; builds a native Swift client; `--quantize 8` = 8-bit LM backbone.
- vLLM-Omni: `pip install vllm==0.32.0 vllm-omni==0.32.0` plus Haru plugins; web demo can use it via `--backend vllm`; real-time full-duplex WebSocket protocol, not Chat Completions.

Download: `modelscope download higurashi-ai/Haru-4B`; code: `git clone https://github.com/higurashi-ai/Haru.git`. All need an authorised reference voice: clean single-speaker WAV, 3 s to 3 min. Wired headset reduces latency and echo.

## Links

- https://modelscope.cn/models/higurashi-ai/Haru-4B
- https://modelscope.cn/models/higurashi-ai/FastDialogueSidon
- https://modelscope.cn/studios/AI-ModelScope/Haru-4B
- https://github.com/higurashi-ai/Haru

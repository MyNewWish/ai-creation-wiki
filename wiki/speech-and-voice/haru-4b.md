# Haru-4B (Higurashi AI)

> Sources: 魔搭ModelScope社区 (WeChat), "Haru-4B开源：边听边说的全双工语音模型，支持160多种语言，MacBook 延迟仅 65 毫秒", 2026-11-16
> Raw: [2026-11-16-haru-4b-full-duplex-speech-model](../../raw/speech-and-voice/2026-11-16-haru-4b-full-duplex-speech-model.md)
> Updated: 2026-12-14

## Overview

Haru-4B is a 4B-parameter, open-weights, full-duplex spoken dialogue foundation model from Higurashi AI. It listens and speaks at the same time, so it can start replying before the user finishes. It learned backchannels, interruptions and turn-taking from 4,000 万小时 (40 million hours) of real speech in 160-plus languages. It deliberately avoids turn-by-turn dialogues synthesised with LLMs or TTS.

On a MacBook its end-to-end latency is about 65 ms. Text prompts and reference audio control persona, speaking style and voice.

The release has two models:
- the Haru-4B pretrained base model;
- FastDialogueSidon, a speech separation and restoration model. It rebuilds mono recordings of mixed conversations into time-aligned full-duplex streams, and supplied Haru's training data.

Weights are on ModelScope (`higurashi-ai/Haru-4B`, `higurashi-ai/FastDialogueSidon`), code on GitHub (`higurashi-ai/Haru`), and there is a ModelScope Studio demo. The source is ModelScope's own announcement post. It states no licence and gives no quality benchmarks beyond latency.

## Architecture: native full duplex at 7.5Hz

Haru-4B is built on Qwen3.5-4B. One language model handles both input and output speech.

- **Three synchronised streams.** The streams are user audio in, model audio out and model text. Their embeddings are added element by element and fed to the shared LM, instead of being interleaved token by token. The post says this cuts context length to a third and keeps the text stream continuous.
- **Continuous 7.5Hz speech tokens.** Most speech LMs use discrete RVQ codebook tokens. Haru instead uses 64-dimensional continuous acoustic latents at only 7.5Hz, so each token covers about 133 ms of speech. That means fewer sequential LM steps.
- **One-step generation.** A lightweight MLP head turns LM hidden states directly into acoustic tokens, in a next-latent diffusion setup. It is trained with Flow Matching and then MeanFlow distillation, so each token needs one sampling step. There is no iterative flow sampling and no extra acoustic Transformer.
- **Chunk-level text alignment.** Text is written as chunks followed by padding and a dedicated end-of-padding token, which predicts when to start speaking. This bridges the different time resolutions of text and audio and reduces forgetting of the LM's knowledge.

The result is 7.5 autoregressive audio steps per second at inference.

## Training

- **Data.** Over 4000 万小时 of speech in 160-plus languages, nine of them major languages. LLM-generated dialogue and TTS speech were excluded on purpose, because real recordings hold the interruptions, hesitations, backchannels and overlaps that synthetic data lacks.
- **Stage 1: mono speech.** A mix of tasks adapted Qwen3.5-4B to speech:
  - speech recognition;
  - speech and text continuation;
  - text-only rehearsal, to limit forgetting.
- **Stage 2: full duplex.** Over 1300 万小时 of separated full-duplex conversations, with samples up to 60 minutes long. Each sample got a generated persona prompt plus same-speaker reference audio, which is what enables persona and voice control.
- **Compute.**
  - Custom Triton kernels speed up preprocessing (the codec, Sidon, FastDialogueSidon).
  - Pretraining ran on 256 NVIDIA B200 GPUs for about 8 days, on Megatron-LM.

## Latency

A native Swift app with custom Metal kernels on an Apple M1 Max MacBook, using int8 weights:

| Stage | Latency (int8) |
|---|---|
| Input (mic → app) | 5.3 ± 0.0 ms |
| One model step | 34.2 ± 0.5 ms |
| Socket and hand-off | 4.1 ± 0.3 ms |
| Output wait (15 ms margin plus scheduling) | 13.3 ± 1.5 ms |
| Output (app → headphones) | 8.1 ± 0.2 ms |
| Total (p50) | 65.2 ± 1.5 ms |

This includes wired mic and headphone I/O but **not audio framing**. At 7.5Hz, framing adds up to 133 ms more of algorithmic latency. On an NVIDIA B300, encoding, decoding and one LM step together take about 15 ms, served through vLLM-Omni.

## Running it

There are three implementations, all sharing the same weights:

- **PyTorch web demo.** Needs an NVIDIA GPU with about 12 GB of VRAM. `python -m haru.server --device cuda` serves the demo on port 8998. In the browser you allow the mic, pick a persona and upload a reference voice.
- **MLX on Mac.** Needs Apple Silicon on macOS 13+, ideally 16 GB of RAM or more, plus Python 3.10+ and the Command Line Tools. It builds a native Swift client, and `--quantize 8` runs the LM backbone in 8 bits.
- **vLLM-Omni.** For concurrent serving, pinned to `vllm==0.32.0` and `vllm-omni==0.32.0` with Haru plugins. The web demo can use it as a backend. It speaks a real-time full-duplex WebSocket protocol, not the Chat Completions API.

All three need a reference voice you are authorised to use: a clean, single-speaker WAV of 3 seconds to 3 minutes. Wired headphones and mic cut device latency and echo.

## See Also

- [VibeVoice (Microsoft)](vibevoice.md): long-form multi-speaker TTS with voice cloning, turn-based rather than full duplex
- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md)
- [Ming Voice (JMS1717)](ming-voice.md), a local always-on assistant that gets ~0.23 s replies from a turn-based speech-to-speech model via speculation and rollback

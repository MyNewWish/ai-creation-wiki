# ZONOS3-Small (Zyphra): one open 61B-MoE model for expressive TTS, tagged ASR and audio understanding

> Sources: Zyphra, ZONOS3-Small Hugging Face model card, collected 2026-12-24; oldpan博客 (WeChat), "61B 只激活 3.9B！ZONOS3-Small 开源！", 2026-12-24
> Raw: [zonos3-small-model-card](../../raw/speech-and-voice/zonos3-small-model-card.md); [2026-12-24-zonos3-small-61b-3-9b-active](../../raw/speech-and-voice/2026-12-24-zonos3-small-61b-3-9b-active.md)
> Updated: 2026-12-25

## Overview

ZONOS3-Small is Zyphra's **Apache-2.0** audio-language model. Despite the name, it is a **Mixture-of-Experts with 61B total parameters and 3.9B active per token**. One model does four jobs:
- **speech synthesis**, with voice cloning and voice design;
- **speech recognition and translation**;
- **audio understanding** ("Omni");
- **sound generation and continuation**.

It is controlled in natural language, and the weights, the training data index and an inference engine are all open.

"Small" is a **server model**, built for NVIDIA H100s. For phones, laptops and browsers, Zyphra points to the sibling **ZONOS3-Mini** with WebGPU and GGML runtimes. The WeChat post notes that the release is a **Base checkpoint**, with the post-trained version still to come.

## What it does

- **Expressive TTS:**
  - **Clone a voice** zero-shot from up to 240 seconds of reference clips, or **design one from a description** (e.g. "Whispering, close to the mic asmr speaker").
  - Steer delivery with inline tags such as `[laughs]`, `[seething and growling with rage]` or `[dog barking in the background]`, 65 canonical sound events, and timed `[pause:x]` gaps.
  - **Multi-speaker scenes** with `[speaker:1]`, `[speaker:2]` and so on.
- **Descriptive ASR:**
  - The system prompt sets the output, from a clean transcript to speaker turns, JSON utterance cards, or a transcript that **tags who is speaking, their emotion, breaths and background sounds**.
  - Speech translation into 195 target languages.
- **The round trip.** The post highlights this: transcribe a recording *with* its delivery tags, then have the same model re-perform the tagged text.
- **Omni.** It answers questions about a clip or describes its events and recording environment, with structured output and OpenAI-format tool use.

## Architecture (from the card)

| Part | Spec |
|---|---|
| Size | 61B total / 3.9B active |
| Backbone | 48 layers: 36 Gated DeltaNet + 12 global attention (3:1 hybrid) |
| MoE | 256 experts, **8 active** per token, routed in a 640-dimensional latent space |
| Codec | Zyphra Audio Codec 1 (ZAC 1): 15 fps, 10 codebooks, 44.1 kHz |
| Audio compression | input audio compressed **2×** for voice references and **8×** for ASR/Omni (about 5× faster ASR/Omni prefill) |
| Training | 269,000 steps × 12M tokens per step, Muon + AdamW; data is 58% speech with transcripts (~5M hours), 35% text, plus raw audio and audio-language data |

## Benchmarks (Zyphra's own)

- **TTS:**
  - ZTTS2-Eval clean set: **4.84%** macro WER over 35 languages, #1 of 23 full-coverage systems;
  - English and Chinese: **2.52%**;
  - in-the-wild: 4.7%, #2.
- **ASR:** on the Hugging Face Open ASR Leaderboard (v1.20.0) it ranks **#3 overall and #1 among open-weight models**. Long-form English is weaker: 10.27%, #9.
- **Audio understanding:** Big Bench Audio scores 79.4% on its own and **99.1% as a tool for Qwen4-35B-A3B**. The post rightly says the second figure belongs to the pair, not the single model. MMAU shows the same pattern: 74.9% alone, 81.1% as a tool.

## Running it

| Precision | GPUs | GPU memory (card) |
|---|---|---|
| `q8` (default, 8-bit experts) | 1× H100 80 GB | ~73 GiB |
| `nvfp4` (4-bit experts) | 1× H100 80 GB | ~40 GiB |
| `bf16` | 2× H100 80 GB | ~140 GiB |

- Linux x86-64, Python 3.12+ and NVIDIA driver 570+.
- **Servers:** Zyphra's native engine `zonos3-serve` exposes OpenAI-compatible endpoints (`/v1/audio/speech`, `/v1/audio/transcriptions`, `/v1/chat/completions` and a WebSocket stream). vLLM-Omni and SGLang had day-0 support. It also runs in Transformers, and there is a hosted API.
- **Latency:** the card measures time to first audio with a registered voice at 70 ms p95 for one stream, and 220 ms at 16 concurrent.
- **The post's figures differ:**
  - 0.28 s streaming first audio and RTF 0.17 for a BF16 setup with the codec on a third GPU;
  - INT8 expert weights of about 58 GB, fitting one 80GB card;
  - **0.6～0.85 seconds** from the user finishing speaking to first audio, in a ZONOS3-Small → text LLM → ZONOS3-Small voice-agent cascade.

  The card's numbers are for its own engine, so use them for planning.

**Why it matters for voice agents** (the post's point): the model passes **how something was said** (emotion, hesitation, background) to the text LLM along with the words. The LLM can then choose how to answer, and in what tone.

## Where it fits

- **Local and lightweight alternatives:** [cctv-voice-mastering](cctv-voice-mastering.md) shapes Edge-TTS output, and [earshot](earshot.md) gives agents ears through small local models. ZONOS3-Small is the heavy, server-side, all-in-one option.
- **[Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md):** these need exactly this kind of expressive TTS plus emotion-aware ASR for real-time dialogue.
- **Licence:** Apache-2.0 weights allow commercial use. As with any cloning model, cloning a voice still needs the speaker's consent.

## See Also

- [earshot](earshot.md)
- [cctv-voice-mastering](cctv-voice-mastering.md)
- [Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md)
- [Humanoit](../ai-3d-and-motion/humanoit.md): a 3D character a voice like this could drive
- [talkinghead](../ai-video-creation/talkinghead.md): one photo + speech → lip-synced talking video; 169 MB Ditto student, real time on a 4 GB laptop GPU
- [Four open TTS models tested on one RTX 3090](four-open-tts-models-tested.md): IndexTTS-2.5, CosyVoice 3, Qwen3-TTS 0.6B, Fish S2 Pro; emotion, timbre drift, speed, VRAM, licences

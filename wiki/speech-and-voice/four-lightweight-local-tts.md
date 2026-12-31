# Four lightweight local TTS models with Chinese, from 5 MB to 370 MB: MiliTTS, NeuTTS Mini 1, Pokka Mini, M5-TTS

> Sources: WeChat image post "4款轻量级本地语音合成模型对比：从5MB到370MB，怎么选？", 2026-12-30 (spec comparison, not a same-device test); Hugging Face model cards for kevinzhow/mili-tts, neuphonic/neutts-mini-1 (metadata only, card gated), bgub/pokka and ASLP-lab/M5-TTS, collected 2026-12-31
> Raw: [2026-12-30-four-lightweight-local-tts-5mb-to-370mb](../../raw/speech-and-voice/2026-12-30-four-lightweight-local-tts-5mb-to-370mb.md)
> Updated: 2026-12-31

## Overview

Four text-to-speech models that **speak Chinese, need no discrete GPU and run offline**. They suit apps, games and tools where a multi-GB model or a per-character cloud API is too much. The post compares their **published specs only**; nobody tested them side by side on one device.

| Model | Size | Languages | Cloning | Runs on | Weights licence |
|---|---|---|---|---|---|
| **MiliTTS** (kevinzhow/mili-tts) | ~5.1MB per voice; ~18MB for three voices plus helpers | Chinese-first; Chinese and English | no (preset voices) | Rust + GGUF on CPU, in the browser via WebAssembly | Apache-2.0 |
| **NeuTTS Mini 1** (Neuphonic) | ~81MB core model | 9, Chinese included | yes, plus word timestamps and streaming | phones; very low first-sound latency (vendor figure) | NeuTTS Open License, **revenue threshold for commercial use** |
| **Pokka Mini** (bgub/pokka) | 143 MB (web) / 162 MB | top 15 of Pokka's 25 | full Pokka (497 MB) clones zero-shot; 40 built-in voices | CPU, Metal, WebGPU, WASM | Apache-2.0 |
| **M5-TTS** (ASLP-lab) | ~370MB mobile INT8 build | Mandarin, English, German, French, Japanese, Korean, **Cantonese, Sichuanese** | yes (reference-based checkpoint) | mobile and CPU | Apache-2.0 |

## The picks

- **Lightest:** MiliTTS. Its Q8_0 build runs at about 29–30× real-time on **one CPU core**. It's good for notifications, announcements and small apps. Bilingual Chinese–English versions came out at the end of December.
- **Real-time voice assistants:** NeuTTS Mini 1, with streaming, cloning and timestamps. Its weights are **gated** and the licence caps commercial use by revenue, so read the terms.
- **Most languages:** Pokka Mini. On an Apple M4 Pro, Pokka Mini runs at **75.4× real-time** on Metal, with 15.1 ms to first audio, and 39.7× on pure CPU. Move up to full Pokka for 25 languages and voice cloning.
- **Chinese dialects:** M5-TTS, for Cantonese or Sichuanese reading and mixed Chinese–English text.

**Clone only voices you own or have permission to use;** the M5-TTS card says this too.

## Where these fit in this wiki

- **These are tiny models for CPUs, phones and browsers.** For quality on a GPU (around 3–15 GiB), see [Four open TTS models tested](four-open-tts-models-tested.md): CosyVoice 3, IndexTTS, Qwen3-TTS and Fish S2 Pro.
- **The matching small speech-to-text model:** [TinyASR](tinyasr.md), a ~30–38 MB offline recogniser. Paired with MiliTTS or Pokka Mini, it gives you a fully local voice loop small enough for a browser game.

## See Also

- [Four open TTS models tested](four-open-tts-models-tested.md)
- [TinyASR (Telegram)](tinyasr.md)
- [Voicebox](voicebox.md): includes small engines such as Kokoro and LuxTTS
- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md)
- [Picking an AI voiceover model](five-ai-voiceover-models.md)

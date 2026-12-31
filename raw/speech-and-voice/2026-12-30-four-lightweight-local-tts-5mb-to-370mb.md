# 4款轻量级本地语音合成模型对比：从5MB到370MB，怎么选？ (Four lightweight local TTS models)

> Source: https://mp.weixin.qq.com/s/syB8lR41qphKe8wiruFT0w
> Collected: 2026-12-31
> Published: 2026-12-30 (WeChat image post; account name not shown)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English. The author says the picks are based on public specs, not a same-device test. Model-card facts collected 2026-12-31 from Hugging Face are listed separately below; neutts-mini-1's card is gated and was not read.

## Facts the wiki cites (post)

- Four TTS models that support Chinese, need no discrete GPU and run offline.
- MiliTTS: one voice only 5.1MB; three voices plus helper models about 18MB; Rust + GGUF; runs in the browser; optimised for Chinese; Apache 2.0. For light apps, notifications and announcements.
- NeuTTS Mini 1: core model about 81MB; 9 languages, streaming, voice cloning and word timestamps; official phone tests show first-sound latency in milliseconds; commercial use has a revenue threshold.
- Pokka Mini: slim version about 143MB; 15 languages; CPU, Metal, WebGPU and WASM; the standard version supports voice cloning; Apache 2.0.
- M5-TTS: mobile INT8 version about 370MB; besides Mandarin and English supports Cantonese, Sichuanese and other dialects; for dialect reading and mixed Chinese-English; Apache 2.0.
- Picks: lightest — MiliTTS; real-time interaction — NeuTTS Mini 1; widest languages — Pokka Mini; Chinese dialects — M5-TTS.

## Facts the wiki cites (Hugging Face model cards, collected 2026-12-31)

- kevinzhow/mili-tts: license apache-2.0 (weights, checkpoints and replay data for commercial and non-commercial use); languages zh and en; v0.3.0 and v0.3.1 released 2026-12-31 (first public ZH-EN bilingual trunk); shared trunk Q8_0 4.83 MiB; Q8_0 runs 28.8–30.5x RT synth on 1 core at ~78.4 MiB peak RSS; WebAssembly browser demo.
- neuphonic/neutts-mini-1: license other (neutts-open-license-1.1); languages en, fr, de, es, pt, it, ko, zh, ja; gated access.
- bgub/pokka: license apache-2.0; Pokka covers 25 languages with zero-shot voice cloning and 40 built-in voices on one Rust runtime; Pokka 1.1 tiers: Pokka (421M, 25 languages, 497 MB Q8) and Pokka Mini (91M backbone / 120M with vocoder, top 15 languages, 162 MB Q8 / 143 MB web); on an Apple M4 Pro Pokka Mini runs at 75.4× real-time (15.1 ms time to first audio) on Metal and 39.7× on pure-Rust CPU; tags include webgpu and wasm.
- ASLP-lab/M5-TTS: license apache-2.0; from ASLP@NPU and LycheeAI Lab; a 30M temporal backbone plus a 20M local multi-token decoder; Mandarin, English, German, French, Japanese, Korean, Cantonese and Sichuanese; this checkpoint does reference-based voice cloning; the card says to clone only voices you own or have permission to use.

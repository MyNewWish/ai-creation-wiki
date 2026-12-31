# Telegram 开源语音模型 TinyASR：34MB 一包，75 种语言离线转写 (TinyASR)

> Source: https://mp.weixin.qq.com/s/M-uRR33NSP0hK7Xj1Cll2A
> Collected: 2026-12-31
> Published: 2026-12-31 (WeChat account Ai实用talk)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. Repository facts collected 2026-12-31 from https://github.com/dkaraush/tinyasr (README; Apache-2.0 LICENSE; 13948 stars) and Hugging Face TelegramMessenger/TinyASR (license apache-2.0, 3582 likes, created 2026-12-17).

## Facts the wiki cites (article)

- Telegram open-sourced TinyASR, the speech-to-text engine in its app: one language pack is about 34MB; 75 languages run fully offline; licence changed to Apache 2.0. English is not its strength.
- Size comparison: Whisper Small 967MB, Whisper Large v3 3.1GB.
- Each pack is about 60M parameters with all weights in INT4, gzipped to 30 to 38MB; 75 languages and script variants in 38 packs. Older packs use Zipformer (Xiaomi next-gen Kaldi, ICLR 2024); newer ones use their own Zapformer, designed for numerical stability under low-precision quantisation.
- tinylid language ID is 4MB, a 4-bit Whisper-tiny encoder recognising 78 spoken languages. Paragraph splitting and silence detection are built in. The pipeline is a zero-dependency Rust library with a C interface and a WebAssembly build for browsers.
- Official speed: Samsung Galaxy Z Fold7 about 39 to 48× realtime; Apple M5 Pro 120 to 155×; single-threaded browser about 60×; an hour of audio in about half a minute on a Mac.
- Two modes: streaming while speaking, then a full-context refinement pass over finished recordings. Punctuation, capitalisation, word timestamps and long-text paragraphing come built in.
- Independent test cited by the article: on a 4-core cloud server against faster-whisper, German error rate 9.11% for TinyASR vs 18.95%.
- Official benchmarks: against Whisper Small it won 193 of 197 shared tests. Hindi 10.4% vs Apple Speech 26%; Arabic 5.0% vs Apple dictation 19.1%; Simplified Chinese FLEURS 10.0% vs Apple Speech 9.2%.
- Weaknesses: English FLEURS 7.77% vs Whisper Small 6.69% and Whisper Large v3 4.09%. English AMI meeting audio 27.7% vs Apple Speech 20.6%; an independent room-microphone test rose from 21.8% on a headset to 36.8%. Multi-speaker, far-field and noisy audio are weak.
- Licence: first released under GPL-3.0; on December 30 changed to Apache 2.0 (closed-source and paid apps allowed with notice kept). Trap: the crates.io package is still GPL-3.0; build from GitHub source for the Apache 2.0 version.
- Offline means audio never leaves the device, no rented GPUs or cloud audio pipeline.

## Facts the wiki cites (README)

- ~30–38 MiB gzipped models for 75 languages and script variants, around 120 MiB in RAM.
- ~48× realtime on Samsung Galaxy Z Fold7, ~155× on Apple Silicon (M5 Pro, 4 threads), ~65× on single-threaded WebAssembly (~90×+ with 4 threads in Chrome) in full-context second-pass mode.
- Streaming with live updates plus a chunked full-context second pass with constant ~2–3 MiB audio RAM. Built-in Silero VAD and end-of-turn detection; paragraph splitting for long text via 700 KB tinypar.
- SIMD kernels for ARM, x86_64 and WebAssembly. Build: `cargo build --release --features c-api`. Live web demo and full benchmark pages are published.
- Licence: tinyasr, including the model files, Apache License 2.0. Models trained primarily on YODAS v3 (ESPnet, CC BY 3.0), Creative Commons-licensed YouTube audio.

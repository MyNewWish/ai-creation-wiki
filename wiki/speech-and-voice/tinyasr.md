# TinyASR (Telegram): offline speech-to-text in 75 languages at ~34 MB per language, now Apache-2.0

> Sources: Ai实用talk (WeChat), "Telegram 开源语音模型 TinyASR：34MB 一包，75 种语言离线转写", 2026-12-31; dkaraush/tinyasr GitHub README and licence, and TelegramMessenger/TinyASR on Hugging Face, collected 2026-12-31
> Raw: [2026-12-31-telegram-tinyasr-34mb-75-languages](../../raw/speech-and-voice/2026-12-31-telegram-tinyasr-34mb-75-languages.md)
> Updated: 2026-12-31

## Overview

**TinyASR** is the speech-to-text engine inside the Telegram app, now open source. The code is at dkaraush/tinyasr (13948 stars) and the weights at TelegramMessenger/TinyASR. It goes the opposite way from ever-bigger speech models: **one language pack is about 30–38 MB**. For comparison, Whisper Small is 967MB and Whisper Large v3 is 3.1GB. It covers **75 languages and script variants in 38 packs**, uses around 120 MiB of RAM, and **runs fully offline on a phone, a computer or in a browser**.

- **How it's so small:** each pack has about 60M parameters, all quantised to INT4. The architectures are Zipformer and Telegram's own Zapformer, which is tuned for low-precision quantisation.
- **Batteries included:**
  - **tinylid** identifies the spoken language (78 languages, about 4 MB);
  - Silero VAD detects speech and end-of-turn;
  - punctuation, capitalisation and **word timestamps** come built in;
  - long transcripts are split into paragraphs automatically.
- **Two modes:** streaming text as you speak, then a more accurate full-context pass over the finished recording.
- **Portable:** a zero-dependency Rust library with a C API and a WebAssembly build. There's a live web demo.

## Speed

Official figures, in full-context mode:

| Device | Speed |
|---|---|
| Samsung Galaxy Z Fold7 | ~48× realtime |
| Apple M5 Pro, 4 threads | ~155× realtime |
| Browser WebAssembly, 1 thread | ~65× realtime (90×+ with 4 threads in Chrome) |

On a Mac, an hour of audio takes about half a minute.

## Accuracy: strong outside English, weak in meetings

- **Strong in many languages.** Against Whisper Small it won 193 of 197 shared tests.
  - Hindi: 10.4% error, against Apple Speech's 26%.
  - Arabic: 5.0%, against Apple dictation's 19.1%.
  - Simplified Chinese: 10.0%, close to Apple Speech's 9.2%.
  - German, in an independent test the article cites: 9.11%, against faster-whisper's 18.95%.
- **Not the best for English.** On the FLEURS English test it scored 7.77%, against Whisper Small's 6.69% and Whisper Large v3's 4.09%. For mostly-English work, stay with Whisper or Apple's engine.
- **Weak on meetings and far-field audio.** On meeting audio it scored 27.7%, against Apple Speech's 20.6%. In one test, a room microphone raised errors from 21.8% (headset) to 36.8%. Multiple speakers and noisy rooms are its weak spot.

## Licence: check which build you have

- **The GitHub repo and the Hugging Face weights are Apache-2.0** (switched from GPL-3.0 on December 30). That allows closed-source and paid apps, as long as you keep the notice.
- **The crates.io package was still GPL-3.0** when the article was written. Build from GitHub source to get the Apache-2.0 version.
- **Training data:** mainly YODAS v3, which is Creative Commons YouTube audio under CC BY 3.0.

## For creators

- **Local subtitles and transcripts** for non-English video: a browser or phone can do it with no upload, and word timestamps feed caption tools directly.
- **Dictation and voice commands** in small apps and games, where a 3 GB Whisper model is too heavy.
- **When to pick something else:** for English-heavy, multi-speaker or room recordings, use Whisper (as in [AI Motion Studio](../ai-video-creation/ai-motion-studio.md)'s whisper.cpp caption pipeline or [Voicebox](voicebox.md)).

## See Also

- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md): offline CPU speech models behind one API
- [Voicebox](voicebox.md): local voice studio with Whisper / Parakeet dictation
- [VoiceStudio](voicestudio.md)
- [Ming Voice](ming-voice.md)
- [AI Motion Studio](../ai-video-creation/ai-motion-studio.md)
- [Four lightweight local TTS models](four-lightweight-local-tts.md): MiliTTS (~5 MB), NeuTTS Mini 1, Pokka Mini, M5-TTS (dialects); no GPU needed

# mica-voice and a local Java voice lab

> Sources: 弹壳AI (WeChat), "历时一周，我用 Java 搭了套本地语音实验室：ASR、TTS、声音克隆、声纹识别、说话人分离全跑通", 2026-11-29
> Raw: [2026-11-29-java-local-voice-lab-mica-voice](../../raw/speech-and-voice/2026-11-29-java-local-voice-lab-mica-voice.md)
> Updated: 2026-12-31

## Overview

mica-voice ([lets-mica/mica-voice](https://github.com/lets-mica/mica-voice)) is a Java SDK that wraps sherpa-onnx's native speech engine. It gives offline speech recognition, synthesis, speaker verification and diarization on CPU behind one Java API. A WeChat author (弹壳AI) spent a week building a local "voice lab" on it, to archive 5000多个 family videos without sending children's voices to a cloud model or paying for tokens. This article records the project facts, the seven local models, the pipeline, and the gaps the author found. All of it comes from that one write-up; licence and star count were not collected.

## Why mica-voice

The author compared three families of options:

| Family | Examples | Concern |
|---|---|---|
| Python | FunASR, WhisperX | needs an extra Python runtime in the container |
| C++ | whisper.cpp, sherpa-onnx | Java must call it through hand-written JNI or a subprocess |
| Java wrapper | mica-voice | smaller ecosystem than Python |

The constraints were: models fully offline, fit in a container, run on CPU. mica-voice met both.

## The project

- **Modules:** `core` (pure Java SDK), a Spring Boot `starter`, a solon plugin, and examples.
- **Native layer:** `mica-sherpa-onnx`, a fat jar with native libraries for six platforms bundled, so nothing needs compiling. It comes in with the single Maven dependency `net.dreamlu:mica-voice-core` (2.0.0 used).
- **Capabilities (eight):**
  - offline ASR and streaming ASR
  - TTS
  - speaker ID
  - VAD
  - diarization
  - keyword spotting
  - noise reduction
  - plus a combined “分离 + 转写” service (diarization followed by transcription).
- **Models.** Models load lazily and are cached by directory, type and thread count, so config changes need a restart. Service objects are `AutoCloseable`; use try-with-resources. Models are downloaded separately with the repo's script (HuggingFace; hf-mirror works in China). Point to them with `-Dmica.voice.models-dir`.

## Seven local models (int8, ~846MB total, CPU only)

| Role | Model | Size |
|---|---|---|
| Offline ASR | SenseVoice (zh/en/ja/ko/yue; emotion and audio-event tags; built-in ITN) | ~229MB |
| Streaming ASR | X-ASR (Zipformer Transducer, 960ms chunks) | ~163MB |
| TTS | Kokoro v1.1 int8 (24kHz, zh/en mixed, 103 voices) | ~206MB |
| Speaker ID | 3dspeaker ERes2Net (verification and clustering) | ~38MB |
| Voice cloning | ZipVoice distill (zero-shot) | ~151MB |
| Vocoder | vocos 24khz (for ZipVoice) | ~52MB |
| Diarization | pyannote segmentation-3.0 | ~5.7MB |

FFmpeg extracts the audio track.

## Pipeline: video in, annotated archive out

1. **Extract audio.** `ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 -f wav output.wav` gives 16kHz mono, which sherpa-onnx models expect. 48kHz stereo fed in directly causes errors.
2. **Transcribe** with SenseVoice, `language` set to `auto`.
3. **Split speakers** with the combined diarize-and-transcribe service. The output is time, speaker and text.
4. **Name speakers** by voiceprint. Enroll family members, then match each segment's embedding against them.
5. **Merge** audio results (time, speaker, text, emotion, event) with a vision model's scene description into one JSON record per video. A small local LLM writes the archive summary.

## Gaps the author hit

| Problem | Workaround |
|---|---|
| The starter targets `spring-boot-autoconfigure` 2.7.18, so it doesn't fit Boot 4.2, and it loads every enabled model at startup | use `core` only, with your own lazy wiring |
| `TtsConfig` has a `KOKORO` enum, but `OfflineTtsService` only builds a VITS config, so Kokoro fails through the facade | wire sherpa-onnx directly |
| `SpeakerService` `verify` returns only a boolean, so 1:N thresholds can't be tuned | cache embeddings yourself and use cosine similarity, threshold around 0.5 |
| Cloning and diarization are not in the facade | wire ZipVoice/vocos and pyannote yourself |
| The author's own silence-based splitting (not the VAD model) fragments noisy audio | add VAD later |

## Results

- **Usable for personal use, short of cloud.**
  - SenseVoice was the most reliable model, handling mixed Chinese and English.
  - Diarization works for two speakers but mixes up three or more, especially when people talk over each other.
  - Lazy loading adds a first-call delay of a few seconds.
  - Streaming in 250ms HTTP chunks (not WebSocket) feels less real-time than cloud services.
  - SenseVoice drops words under loud music.
  - ZipVoice clones sound similar but have flat tone and pauses.
- **Clone guard.** The author only lets the tool layer call voice cloning when an authorisation flag is set, because misuse of cloning is worse than misuse of the other capabilities.
- **Trade-off.** It is free and private and works offline, at the cost of accuracy and fluency.

## See Also

- [LocAvatar (locraftapp)](../ai-video-creation/locavatar.md): a local avatar stack that also runs SenseVoice ASR, local TTS and voice cloning
- [CS Board (白板声画工坊)](../ai-video-creation/cs-board.md): local video workbench with voice cloning
- [VibeVoice (Microsoft)](vibevoice.md): open long-form, multi-speaker TTS with 10-second voice cloning (GPU, not CPU)
- [VoiceStudio](voicestudio.md), a ready-made local voice app over many engines including sherpa-onnx
- [TinyASR](tinyasr.md): Telegram's offline speech-to-text, ~30–38 MB per language, 75 languages, Apache-2.0; weak on English meetings

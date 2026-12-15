# 历时一周，我用 Java 搭了套本地语音实验室：ASR、TTS、声音克隆、声纹识别、说话人分离全跑通

> Source: https://mp.weixin.qq.com/s/mTZu0VksIlw7rS48PzZgdA (WeChat article by 弹壳AI)
> Collected: 2026-12-14
> Published: 2026-11-29

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English. Read the original at the source link above.

## Motivation

The author wanted AI to classify and summarise 5000+ family videos (who said what, when). Sending everything to an online multimodal model worked but was slow, expensive in tokens, and meant uploading family voices to someone else's server. Plan: a local "voice lab" — extract audio, transcribe, voiceprint enroll/identify, diarize and map speakers to family names, merge with vision-model scene descriptions, and have a small local LLM write archive notes. Repo chosen: https://github.com/lets-mica/mica-voice

## Options compared

| Family | Examples | Pros | Concern |
|---|---|---|---|
| Python | FunASR, WhisperX | many models, active community | extra Python runtime in the container |
| C++ | whisper.cpp, sherpa-onnx | fast, offline | Java needs hand-written JNI or a subprocess |
| Java wrapper | mica-voice | direct dependency, unified API | smaller ecosystem |

Constraints: models fully offline (no phoning home), fit in a container, run on CPU. mica-voice met them.

## mica-voice facts

- Modules: `core` (pure Java SDK), Spring Boot `starter`, solon plugin, examples.
- Native layer: `mica-sherpa-onnx`, a sherpa-onnx native fat jar with .so files for six platforms; no compiling. Pulled in transitively by `net.dreamlu:mica-voice-core:2.0.0`.
- Eight capabilities: offline ASR, streaming ASR, TTS, speaker ID, VAD, diarization, keyword spotting, noise reduction; plus a combined diarization + transcription service.
- Models lazily loaded and cached by directory + type + thread count; config changes need a process restart. Service objects are `AutoCloseable` (official examples use try-with-resources). `MicaVoiceConfig` sets models root and threads.
- `AsrResult` fields: text, language, emotion, event, costMs (emotion/event are SenseVoice-specific).
- Models are not shipped in the jar; repo has download scripts (SenseVoice and X-ASR from HuggingFace; hf-mirror usable in China). Default root `./models`, override with `-Dmica.voice.models-dir`.

Stack used: Java 21, Spring Boot 4.2.0, Spring AI 2.1.0 (not used for voice), React 18 + antd 6, mica-voice-core 2.0.0, mica-sherpa-onnx 2.0.0.

## Seven local models (int8, ~846MB total, no GPU)

| Role | Model | Size | Notes |
|---|---|---|---|
| Offline ASR | SenseVoice (sense-voice-zh-en-ja-ko-yue-2024-07-17) | ~229MB | zh/en/ja/ko/yue, emotion + audio-event tags, built-in ITN |
| Streaming ASR | X-ASR | ~163MB | Zipformer Transducer, 960ms chunks |
| TTS | Kokoro v1.1 int8 | ~206MB | 24kHz, zh/en mixed, 103 voices |
| Speaker ID | 3dspeaker ERes2Net | ~38MB | verification and clustering |
| Voice cloning | ZipVoice distill | ~151MB | zero-shot |
| Vocoder | vocos 24khz | ~52MB | paired with ZipVoice |
| Diarization | pyannote segmentation-3.0 | ~5.7MB | segmentation model |

FFmpeg handles audio extraction.

## Pipeline

1. Extract audio to 16kHz mono: `ffmpeg -i input.mp4 -vn -ac 1 -ar 16000 -f wav output.wav` (sherpa-onnx models expect 16kHz; 48kHz stereo causes noise/errors).
2. Transcribe with SenseVoice, `language=auto`; handled mixed Chinese/English.
3. Diarize + transcribe with the combined service (pyannote segments, then per-segment ASR) → speaker/start/end/text.
4. Map speaker_0/1 to names via enrolled voiceprints and embedding search above a threshold.
5. Merge time, speaker, text, emotion, event with the vision model's scene description into one JSON per video.

## Problems and workarounds

| Problem | Workaround |
|---|---|
| Starter depends on spring-boot-autoconfigure 2.7.18 (incompatible with Boot 4.2) and loads all enabled models at startup | use `core` only, own lazy wiring |
| `TtsConfig` has `ModelType.KOKORO`, but `OfflineTtsService` only builds a VITS config | wire sherpa-onnx directly |
| `SpeakerService` has only enroll/verify/search; verify returns boolean, no similarity score, so 1:N thresholds untunable | cache embeddings, cosine similarity, threshold ~0.5 |
| Cloning and diarization not in the facade | wire ZipVoice/vocos and pyannote directly |
| Own silence-based splitting (not the VAD model, to load one fewer model) fragments noisy audio | add VAD later |
| Config changes not applied | restart (instances cached) |
| Mixed sample rates | ffmpeg to 16k mono |

Streaming ASR: frontend POSTs PCM16 in 250ms chunks; backend start/chunk/finish/abort endpoints, no WebSocket (simpler; fine on LAN for an internal tool). Voice cloning is gated behind an authorisation flag at the tool layer because cloning misuse is more serious than other capabilities.

## Results

- SenseVoice the most stable; handles colloquial Chinese, mixed zh/en, mild accents.
- Diarization fine for two speakers; mixes up three or more and overlapping speech.
- Lazy loading means a few seconds' delay on first call; 250ms streaming feels less real-time than cloud.
- Long-audio silence splitting fragments in noise; SenseVoice drops words under loud background music.
- ZipVoice clones sound similar but tone and pauses are flat.
- Overall less fluent and accurate than online models, but free, private, offline — acceptable for personal use.

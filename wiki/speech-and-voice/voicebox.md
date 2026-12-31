# Voicebox (jamiepine): a local voice studio for cloning, dictation and agent speech

> Sources: Voicebox Contributors, jamiepine/voicebox GitHub README and RESPONSIBLE_USE.md, collected 2026-12-22
> Raw: [voicebox-readme](../../raw/speech-and-voice/voicebox-readme.md)
> Updated: 2026-12-31

## Overview

Voicebox (jamiepine/voicebox, MIT, 63416 stars at collection) is a local-first desktop "AI voice studio". It pitches itself as a free alternative to **ElevenLabs** (voice output) and **WisprFlow** (voice input) in one app. In a single app it covers:

- voice cloning from a few seconds of audio;
- speech in 23 languages across 9 TTS engines;
- dictation into any text field from a global hotkey;
- speech for AI agents, in a voice you own.

Models, voice data and recordings stay on your machine. The app is built with Tauri (Rust), not Electron. It runs on:

- macOS with MLX/Metal;
- Windows with CUDA;
- Linux with CUDA or ROCm;
- Docker.

Version 0.7 is the last release with an Intel Mac build.

The project says it is built and maintained with the agent platform Capy. An agent thread directs the work day to day, and others test, rebase and review contributor pull requests.

## Engines

| Engine | Languages | Strength | Weights licence |
|---|---|---|---|
| Qwen3-TTS (0.6B / 1.7B) | 10 | multilingual cloning; delivery instructions such as whisper | Apache-2.0 |
| Qwen CustomVoice | 10 | 9 presets with natural-language delivery control | Apache-2.0 |
| Qwen VoiceDesign | 10 | builds a voice from a written description | Apache-2.0 |
| LuxTTS | English | ~1GB VRAM, 48kHz, 150x realtime on CPU | Apache-2.0 |
| Chatterbox Multilingual | 23 | broadest language coverage | MIT |
| Chatterbox Turbo | English | 350M; tags such as `[laugh]`, `[sigh]`, `[whispering]` | MIT |
| TADA (1B / 3B) | 10 | 700s+ coherent audio | Llama-3.2 |
| Kokoro | 8 | 54 presets, 82M, fast on CPU | Apache-2.0 |
| OmniVoice | 24 | zero-shot cloning plus attribute-based voice design; opt-in | **CC-BY-NC, no commercial use** |

**Code is MIT, weights are not uniform.** The weights licence is what governs the audio you generate. Every engine allows commercial use except OmniVoice. The app shows each licence as a badge.

## What creators can use

- **Long scripts.**
  - Text is split at sentence boundaries and crossfaded back together, up to 50,000 characters, with every engine.
  - The splitter respects CJK, Arabic and Indic punctuation and `[tags]`.
  - Stories can be exported as chaptered M4B audiobooks or MP3.
- **Stories editor.** A multi-track timeline for conversations, podcasts and narratives, with trimming, splitting and version pinning.
- **Effects.** Eight [pedalboard](https://github.com/spotify/pedalboard) effects (pitch, reverb, delay, chorus, compressor, gain, high-pass and low-pass filters) and presets such as Robotic and Radio. Effects can be set per voice profile.
- **Versions.** Each generation keeps the original, effect versions and re-seeded takes, with their lineage recorded.
- **Voice personalities.**
  - You attach a persona to a voice, and a bundled local Qwen3 LLM (0.6B, 1.7B or 4B) writes or rewrites lines in character.
  - The README names interactive game characters as a use case.
- **Dictation and Captures.**
  - Speech-to-text uses Whisper (Base to Large, plus Turbo) or Parakeet for 25 European languages.
  - The LLM can optionally clean up fillers and false starts before pasting.
  - Auto-paste into the focused field works on macOS only; Windows and Linux are on the roadmap.
  - Every recording is kept with its transcript and can become a voice sample.

## For agents and apps

- **MCP.** One tool call makes an agent speak in a cloned voice: `voicebox_speak({ text, profile })`.
  - It installs over HTTP at `127.0.0.1:17493/mcp`. For clients that only speak stdio, there is a bundled `voicebox-mcp` binary.
  - You can pin a voice per agent, for example one for Claude Code and another for Cursor, so you can tell who is talking.
  - Agent speech always shows an on-screen pill, so there is no silent background speech.
  - `personality: true` routes the text through the persona LLM first.
- **REST.** `/generate`, `/speak`, `/transcribe` and `/profiles` on port 17493.
- **OpenAI-compatible.** `POST /v1/audio/speech`, so any OpenAI TTS client works by changing the base URL.
- **Bring your own LLM** for refinement and personalities, through any OpenAI-compatible endpoint.
- **Security note.** Version 0.7 hardened the local API against DNS rebinding and cross-site requests. Read the changelog first if you expose it through a proxy, a LAN hostname or Docker port mapping.

## Responsible use

The project cannot check who owns a voice sample. Its `RESPONSIBLE_USE.md` rules are:

- **Allowed:** cloning your own voice, voices you have explicit permission for, and licensed or public-domain material.
- **Prohibited:** impersonation, fraud, getting past voice authentication, harassment, and misleading political, financial or medical audio.
- **Disclosure:** say that published audio is AI-generated where law or platform policy requires it.

## Roadmap

- Qwen3-ASR for better CJK transcription;
- streaming transcription;
- end-to-end speech LLMs (Moshi, GLM-4-Voice, Qwen2.5 Omni);
- mic plus system-audio capture;
- a plugin architecture;
- a mobile companion.

## Compared with neighbours

- **[VoiceStudio](voicestudio.md)** is AGPL. It is Electron-based, with mobile apps and video dubbing. Voicebox is MIT and Tauri-based, and adds dictation and an agent voice layer over MCP.
- **[VibeVoice](vibevoice.md)** is a single speech model. Voicebox is a studio that hosts several models.

## See Also

- [VoiceStudio](voicestudio.md)
- [VibeVoice](vibevoice.md)
- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md)
- [Shawarma Legend](../game-design-cases/shawarma-legend.md): AI voices in a shipped game
- [Picking an AI voiceover model](five-ai-voiceover-models.md): MiniMax, Qwen3-TTS, ElevenLabs, Fish Speech, VibeVoice, and a consent checklist
- [cctv-voice-mastering](cctv-voice-mastering.md): local DSP chain (breath gaps, broadcast EQ, 120 ms look-ahead ducking, -14 LUFS) to master any TTS voiceover
- [Four open TTS models tested on one RTX 3090](four-open-tts-models-tested.md): IndexTTS-2.5, CosyVoice 3, Qwen3-TTS 0.6B, Fish S2 Pro; emotion, timbre drift, speed, VRAM, licences
- [SoulPlay-27B](../ai-game-creation/soulplay-27b.md): open chat model tuned for natural, empathetic dialogue (NPCs, companions)
- [TinyASR](tinyasr.md): Telegram's offline speech-to-text, ~30–38 MB per language, 75 languages, Apache-2.0; weak on English meetings
- [Four lightweight local TTS models](four-lightweight-local-tts.md): MiliTTS (~5 MB), NeuTTS Mini 1, Pokka Mini, M5-TTS (dialects); no GPU needed

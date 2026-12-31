# VoiceStudio (debpalash/VoiceStudio)

> Sources: Palash Debnath and contributors, VoiceStudio GitHub README, LICENSE-NOTICE, CHANGELOG and feature catalog, collected 2026-12-17
> Raw: [voicestudio-readme](../../raw/speech-and-voice/voicestudio-readme.md)
> Updated: 2026-12-31

## Overview

VoiceStudio is a local-first "AI voice studio. On your device." It does voice cloning, voice design, video dubbing, dictation, transcription and narration, and claims to cover 646 languages. It runs on desktops, servers, phones and tablets. It is maintained by Yupcha Softwares Private Limited.
- **Licence:** AGPL-3.0, so commercial use is allowed under its terms.
- **Release:** 0.6.1, from 2026-12-12. The desktop app is built on Electron; users of 0.5.3 or older (the Tauri app) must install the new app separately.
- **Star count:** not collected.

Unlike single-model releases such as [VibeVoice](vibevoice.md) or [Haru-4B](haru-4b.md), it is a **front end and model manager** over dozens of open speech engines.

## Features

- **Voice cloning** from a clean reference recording.
- **Voice design**: describe a voice in words and generate it.
- **Video dubbing**: translate and re-voice a video with speech timed to the original, including multi-speaker dubbing.
- **Dictation and transcription**: a floating dictation widget and local transcription (whisper.cpp among the ASR options).
- **Narration and batch**: stories, audiobooks and queued jobs.
- **Automation**: a local API, an MCP server, reusable recipes and watch folders.
- **Utilities**: vocal isolation, speaker diarization, AI watermarking, GPU auto-detect.

## Engines

The default engine is k2-fsa/OmniVoice. The Model Manager lets you download only what you need, and the app asks before every download. The catalog includes:
- CosyVoice 3
- IndexTTS 2.5
- VoxCPM2
- MOSS-TTS-v1.5 and MOSS-TTS-Nano
- dots.tts
- Confucius4-TTS
- gpt-sovits
- KittenTTS
- MLX-Audio
- sherpa-onnx
- ming-tts
- GGUF builds of OmniVoice and CosyVoice

## Platforms

| Platform | Notes |
|---|---|
| macOS | 13.3+ on Apple Silicon (Metal); Homebrew cask, DMG or a curl installer. Intel Macs only as a UI to a remote backend |
| Windows | 10/11 x64 with CUDA, opt-in AMD ROCm, or CPU; PowerShell installer or Microsoft Store. ARM is experimental |
| Linux | x64 via AUR, Snap, DEB, AppImage or Nix; Vulkan for GGUF engines |
| Docker | `ghcr.io/debpalash/voicestudio:stable`, port 3900, protected by an `OMNIVOICE_API_KEY` |
| Mobile (preview) | Android 10+ (APK, F-Droid, Obtainium) and iOS/iPadOS 17+ (App Store), on-device and offline after model download |

It runs fully on CPU, just slower. For agents, you can have a coding agent install it from `docs/install/agent.md`, and `npx skills add debpalash/VoiceStudio` adds agent skills for audio work and for maintaining the repo.

## Licensing and paid tiers

- **App licence.** AGPL-3.0 is free, commercial use included. If you serve a modified version over a network, you must publish its source. Embedding it in a closed product requires a paid commercial licence.
- **Pro** is a closed-source build, with an account and a 7-day refund. It adds a commercial licence for client work, up to 3 devices and remote GPU jobs.
- **Cloud** is a hosted voice and dubbing API that is not available yet (early access).
- **Model weights are separate.** The default OmniVoice weights are **non-commercial (CC-BY-NC)**, so check each model's licence in the Model Manager before client work.
- **Responsible use.** Clone a voice only with its owner's permission. The README disclaimer forbids impersonation and fraud.

## See Also

- [VibeVoice (Microsoft)](vibevoice.md)
- [Haru-4B](haru-4b.md)
- [mica-voice and a local Java voice lab](mica-voice-local-voice-lab.md), also built on sherpa-onnx
- [CS Board](../ai-video-creation/cs-board.md), local voice cloning with IndexTTS 2.5 for videos
- [Ming Voice (JMS1717)](ming-voice.md), a local real-time voice assistant for AMD GPUs
- [Voicebox](voicebox.md): MIT Tauri voice studio with 9 TTS engines, dictation and MCP agent speech
- [Picking an AI voiceover model](five-ai-voiceover-models.md): MiniMax, Qwen3-TTS, ElevenLabs, Fish Speech, VibeVoice, and a consent checklist
- [Seven agent skills for explainer and motion video](../ai-video-creation/seven-video-ai-skills.md): sweety-handdraw-video voices with VoiceStudio
- [cctv-voice-mastering](cctv-voice-mastering.md): local DSP chain (breath gaps, broadcast EQ, 120 ms look-ahead ducking, -14 LUFS) to master any TTS voiceover
- [Four open TTS models tested on one RTX 3090](four-open-tts-models-tested.md): IndexTTS-2.5, CosyVoice 3, Qwen3-TTS 0.6B, Fish S2 Pro; emotion, timbre drift, speed, VRAM, licences
- [TinyASR](tinyasr.md): Telegram's offline speech-to-text, ~30–38 MB per language, 75 languages, Apache-2.0; weak on English meetings

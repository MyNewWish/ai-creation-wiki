# VoiceStudio (debpalash/VoiceStudio) — README excerpt

> Source: https://github.com/debpalash/VoiceStudio (README.md, LICENSE-NOTICE.md, CHANGELOG.md and docs/feature-catalog.md at commit a9855fc026b9344b87f33d2ed39dc3a520329451, committed 2026-12-13)
> Collected: 2026-12-17
> Published: Unknown

> **Note:** VoiceStudio is licensed AGPL-3.0-only (copyleft, not permissive), so per this repo's rule only an excerpt is kept: facts the wiki cites, paraphrased, with names, numbers and commands verbatim. Star count not collected (GitHub API not available for this repo in this session). Read the original at the source link above.

## Identity

- Tagline: "AI voice studio. On your device." — "Clone, design, dub, dictate, transcribe and narrate in 646 languages." Runs on laptops, desktops, servers, phones and tablets.
- Website voicestudio.sh. Copyright 2024-present Palash Debnath and VoiceStudio contributors; maintained by Yupcha Softwares Private Limited; contributors sign a CLA. Core team: Palash Debnath (creator), Shimul Debnath.
- Latest changelog entry: [0.6.1] — 2026-12-12 (50 interface languages; fixes for stalled generation, 8 GB Macs, low-VRAM offload, Windows ROCm 7 transcription; Tagalog added to dubbing languages; MCP can require the API key). Upgrading from 0.5.3 or older (the Tauri app) needs the new Electron app installed separately.

## Features

- Voice cloning from a clean reference recording; video dubbing (translate and dub with speech timed to the original); voice design (describe a voice in words); local models (choose engines, download only needed models, the app asks before downloading).
- Dictate & transcribe (floating dictation widget, local transcription); narrate & batch (stories, audiobooks, queued jobs); connect & automate (local API, MCP, reusable recipes, watch folders).
- Feature catalog also lists vocal isolation, speaker diarization, AI watermark, GPU auto-detect.
- Default engine "VoiceStudio" powered by k2-fsa/OmniVoice; other speech engines include CosyVoice 3, KittenTTS, MLX-Audio, VoxCPM2, MOSS-TTS-Nano, gpt-sovits, sherpa-onnx, IndexTTS 2.5, omnivoice-gguf, supertonic3, MOSS-TTS-v1.5, dots.tts, Confucius4-TTS, ming-tts, pockettts, audiocpp; whisper.cpp ASR.

## Platforms and install

- macOS 13.3+ Apple Silicon (Metal/MPS) via Homebrew cask `debpalash/tap/voicestudio`, DMG or `curl -fsSL https://voicestudio.sh/install | sh`; Intel Macs only as a UI to a remote backend.
- Windows 10/11 x64 (NVIDIA CUDA, AMD ROCm opt-in, CPU) via `irm https://voicestudio.sh/install.ps1 | iex`, installer or Microsoft Store; Windows on ARM experimental. Experimental Windows ROCm for RDNA 2 RX 6000 (gfx1030/1031/1032).
- Linux x64 (CUDA, CPU, Vulkan for GGUF engines): AUR `voicestudio-bin`, Snap, DEB, AppImage, Nix.
- Docker: `ghcr.io/debpalash/voicestudio:stable`, serves on port 3900 with an `OMNIVOICE_API_KEY`.
- Android 10+ (APK, F-Droid repo, Obtainium) and iOS / iPadOS 17+ (App Store, IPA), preview, on-device and offline after model download.
- No GPU: fully usable on CPU, just slower. Native GGUF engines can use Vulkan on AMD, Intel and NVIDIA.
- From source: `bun run dev`. With a coding agent: paste an instruction to install following docs/install/agent.md. Agent skills: `npx skills add debpalash/VoiceStudio` (voicestudio, voicestudio-maintainer).

## Licensing and paid tiers

- AGPL-3.0 covers the app, including commercial use under its terms; network-served modified versions must offer source. A paid commercial licence is for embedding in closed-source products.
- VoiceStudio Pro: closed-source build, account required, 7-day full refund; commercial licence for client work; one user on up to 3 devices; send jobs to other GPUs.
- VoiceStudio Cloud: hosted voice and dubbing API, coming soon, early access.
- Neither licence covers model weights: the default OmniVoice weights are non-commercial (CC-BY-NC); the Model Manager shows each model's licence.
- Clone a voice only with its owner's permission; README disclaimer prohibits unauthorized cloning, impersonation and fraud.

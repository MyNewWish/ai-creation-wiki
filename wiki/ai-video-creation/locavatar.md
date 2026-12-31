# LocAvatar (locraftapp)

> Sources: locraftapp, LocAvatar GitHub README, benchmarks, notices and licence, collected 2026-12-12; social-media post on LocAvatar (pasted by the user), collected 2026-12-12
> Raw: [locavatar-readme](../../raw/ai-video-creation/locavatar-readme.md); [locavatar-social-post](../../raw/ai-video-creation/locavatar-social-post.md)
> Updated: 2026-12-31

## Overview

LocAvatar (locraftapp/locavatar) runs a **real-time interactive AI avatar** (数字人) on a local NVIDIA GPU. You talk to a portrait in the browser, and it answers with a lip-synced video.

It ports the Vidu S3 Avatar pipeline, from Shengshu Technology's Vidu S team, to a native C++20/CUDA engine. The whole voice-to-video stack runs locally:
- **VAD:** Silero VAD
- **ASR:** SenseVoice-Small-INT8
- **TTS:** MOSS-TTS-Nano-100M
- **Video:** Vidu S3 Avatar Mini INT4
- **Super-resolution:** NanoVSR, 2×/4×

The README's headline numbers:
- **RTX 5090:** 40.66 fps at 768×1280 (1.69× real time)
- **RTX 4090:** 24.39 fps at 576×960

As of collection the repo had 127 stars. It was created 2026-12-09 and last pushed 2026-12-12. Linux with NVIDIA CUDA (`sm_75` / `sm_89` / `sm_120`) is supported; Windows and macOS are "Coming Soon".

A social-media post promoting it describes it as fully open source (完全开源) and not a Python wrapper (不是 Python 套壳). The repo's own files qualify both claims; see the Status blocks below.

## How it works

The live pipeline:
1. Browser microphone, over WebRTC or WebSocket.
2. A Python media bridge.
3. Silero VAD, with a 0.4s endpoint.
4. SenseVoice ASR.
5. A built-in or OpenAI-compatible LLM.
6. MOSS-TTS on CUDA, producing 48 kHz stereo.
7. A resident `vidu_generate --live-worker` process, which streams 0.5 s RGB+PCM windows back to the browser with a 5-frame crossfade.

Real-time engineering the README calls out:
- **Barge-in.** Speaking over the avatar sends `{"cancel": id}` to the worker, which stops the render at the next 0.5 s window boundary.
- **Voice switching without a restart.** Changing voice keeps the worker and idle loop in VRAM and re-renders only the introductions (~17 s), instead of a full CUDA/TRT warmup (~110 s+).
- **Voice cloning.** Upload or record 1–15 s of clean speech in the Web UI; longer clips are trimmed to 15 s. The clone applies without restarting the video worker. There is also a CLI (`vidu_live_tts.py --clone`).
- **Any portrait, any aspect ratio.** Short side from `288×2` up to `768`. Images are fitted to the engine's 32-pixel grid by centre crop or mirrored blurred padding.
- **Dialogue.** Built-in replies need no configuration. Alternatively, connect several OpenAI-compatible Chat Completions LLMs from the Web UI.

Speed-ups behind the numbers:
- **MXFP8 projection caches + SageAttention + fused kernels** (Blackwell only). These take the RTX 5090 from 17.17 fps to 40.66 fps (2.37×).
- **Channels-last LightVAE** and fused convolutions.
- **NanoVSR weight folding** with strip tiling.
- **Blackwell NVFP4 weights.** Backbone + Refiner shrink from 31.60 GiB (INT4 + INT8) to 12.63 GiB.
- **Persistent `--weight-cache`.** Backbone + Refiner load drops from ~60 s to ~4.7 s, with bit-exact output.

## Performance (README and BENCHMARKS.md)

All runs: `vidu_generate --benchmark`, 5 s of driving audio, 120 frames at 24 fps, seed 42.

| Hardware | Base → output | Throughput | Notes |
|---|---|---:|---|
| RTX 5090 | 384×640 → 768×1280 | 40.66 fps | 1.69× real time; MXFP8 + SageAttention; baseline 17.17 fps |
| RTX 5090 | 480×800 → 960×1600 | 26.99 fps | 1.12× real time |
| RTX 4090 | 288×480 → 576×960 | 24.39 fps | BF16 projection cache; 21.10 fps before optimisation |
| 4× RTX 2080 Ti (`--pipeline`) | 288×480 → 576×960 | 16.17 fps | 4.69 fps with `--no-pipeline` |
| 1× RTX 2080 Ti | 384×640 → 768×1280 | offline | 1 s (24 f) clip: backbone 2.73 s, Refiner 323.74 s |

The README labels the RTX 2080 Ti rows as the `multigpu` branch, though `main` also contains the `--pipeline` code. It says 2-GPU mode and 3090/4090/5090 multi-GPU setups are "code-ready pending verification".

**Conversation latency** (RTX 4090, synthetic Mandarin microphone, measured from the last detected speech):

| Reply type | First reaction | Reply audio |
|---|---:|---:|
| Pre-rendered | 0.69 s | 0.69 s |
| Generated | 0.81 s | 4.83 s |

For generated replies, a pre-rendered acknowledgement plays first while the reply is made. The first window of a generated reply takes around 3.5 s.

The authors note that with a hosted reasoning model answering in 5–8 s, "the provider now costs more than the picture does".

**Speech on the RTX 5090:**
- ASR (ONNX on CPU, 4 threads): 71.4 ms for 4.8 s of audio.
- TTS (ONNX CUDA EP): ~4.5× real time.

## Setup

- **Download the model bundle** (~12.63 GiB of NVFP4 weights can be skipped on non-Blackwell GPUs):

  `hf download locraftapp/vidu-s3-avatar-mini-int4 --local-dir models/avatar-mini-int4`

- **Build requirements:**
  - CUDA Toolkit 12.1+ (RTX 4090) or 12.8+ (RTX 5090)
  - CMake 3.25+ and a C++20 compiler
  - Rust & Cargo, and FFmpeg
  - Python 3.10+ with CUDA-enabled PyTorch 2.8.0, which provides LibTorch and cuDNN
- **CLI:** the binaries are `vidu_generate` and `vidu_validate`.
- **Web demo:** run `apps/web/run-demo.sh` (Python bridge + React frontend, Node.js 22+). It probes the GPU and picks MXFP8, BF16 or `--fast-math` with a matching size.

## Licence and claims checked against the repo

The post's performance, feature and platform claims match the README. The post doesn't mention that the single-2080 Ti mode is benchmarked only on a 1 s clip, with a 323.74 s Refiner pass.

Three framings in the post need qualifying:

> **Status: Disputed**
> **"Fully open source" (完全开源).** The post says this. In the repo, LocAvatar ships under the **Vidu S3 Community Model License Agreement** from Beijing Shengshu Technology, not an OSI licence (GitHub reports NOASSERTION). The agreement:
> - grants rights only in an "Applicable Territory", which excludes the European Union, the United Kingdom, the United States and the Republic of Korea; use there needs separate written authorisation
> - requires notifying the licensor and getting written authorisation once annual revenue exceeds USD 1,000,000
> - forbids using outputs to train other AI models
> - requires showing "Vidu S3" in commercial products' UI
> - attaches an Acceptable Use Policy
>
> Some bundled components have their own terms: T5Gemma (Gemma Terms of Use), Wan2.2 VAE (Apache-2.0), Silero VAD (MIT), and others.

> **Status: Disputed**
> **"Not a Python wrapper" (不是 Python 套壳).** The post says this. In the repo, the video engine is native C++/CUDA (C++ and CUDA source files make up nearly all of the code). However:
> - it links LibTorch (torch_cpu, torch_cuda, c10) taken from a PyTorch 2.8.0 install
> - the web demo's media bridge, ASR, LLM and TTS glue are Python (`apps/web/server/vidu_live*.py`)

> **Status: Disputed**
> **"The whole stack runs on one local card, no cloud GPU."** The post says this. Per the repo, VAD, ASR, TTS, video and upscaling are local, and ASR actually runs on the CPU. The dialogue LLM is local only with the built-in replies; connecting an OpenAI-compatible LLM can mean a hosted provider.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [FreeVideo](freevideo.md): another local video inference engine tuned for consumer GPUs
- [IV Studio](iv-studio.md): local voices with lip-synced lines
- [mica-voice and a local Java voice lab](../speech-and-voice/mica-voice-local-voice-lab.md): SenseVoice, Kokoro, ZipVoice and pyannote on CPU from Java
- [Vidu S3 (Shengshu Technology and Tsinghua)](vidu-s3.md), the upstream model family, with Pro/Mini sizes, licence terms and benchmarks
- [GNM (Google)](../ai-3d-and-motion/gnm.md): Apache-2.0 3D head model with monocular video fitting to OpenXR blendshapes
- [Five open-source digital humans](open-source-digital-humans.md): AIRI, Open-LLM-VTuber, Fay, LiveTalking, Duix-Mobile
- [Five free tools that save video-model credits](five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar

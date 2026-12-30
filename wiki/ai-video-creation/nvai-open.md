# NVAI-open: a local, MIT film-and-asset studio for PC and Mac, with an MCP server for agents

> Sources: Mantux775/NVAI-open README (v1.12.4), collected 2026-12-27; 如此才是 (WeChat), "Mac本地AI创作工作室：图像、视频、配音和音乐", 2026-11-17
> Raw: [nvai-open-readme-excerpt](../../raw/ai-video-creation/nvai-open-readme-excerpt.md); [2026-11-17-nvai-open-mac-local-studio](../../raw/ai-video-creation/2026-11-17-nvai-open-mac-local-studio.md)
> Updated: 2026-12-30

## Overview

**NVAI-open** (Mantux775/NVAI-open, **MIT** code, 102 stars at collection) is a desktop studio that makes **whole short films and assets on your own computer**: images, video with sound, voice, music and 3D models. The layout is like a video editor: media on the left, preview in the middle, timeline below. It runs on **Windows (NVIDIA, AMD Radeon, Intel Arc)** and has a **native Apple Silicon Mac app**. The author says they vibe-coded it for their own projects.

The README's cost pitch: a 15-minute film costs about €4 of electricity locally, against about $100 to $800 with big online services.

## What it does

- **Studio for whole films.** Write one sentence, and an assistant suggests scenes, voice and music, which you approve. **Character cards** keep faces and clothes consistent across shots.
- **Specialised routes:**
  - turn family photos into an animated film;
  - make a music video with beat-synced cuts and lip sync;
  - use **Blender grey blocking** to set camera and motion, then render the shot with MiniMax H3;
  - publish vertical versions with subtitles.
- **Models.** Video with sound in one pass via LTX-2.5, plus MiniMax H3 and Wan 2.2. LongCat makes talking photos. FLUX 3, Qwen-Image and more cover images. Stable Audio covers music, and Qwen3-TTS the narration.
- **Image → 3D.** TripoSG builds the shape, and optionally TRELLIS.2 paints textures. "Take the front from the image" projects the source picture onto the front of the model so lettering survives.
- **Agents can drive it.** A built-in **MCP server** at `127.0.0.1:8100/mcp` lets Claude Code, WorkBuddy, Cursor and others request assets, for example: Make a weathered wooden barrel as a 3D model and put it into Assets/Generated/Meshes. The README notes that Claude Code itself runs in the cloud, so prompts and the images it looks at leave your machine; a local LLM can keep that part home too.
- **Remote GPU.** You can rent your own server when a project outgrows your card. The README's test: €0.64 per hour for an RTX 4080 SUPER.

## Hardware and speed

| | Windows | Mac |
|---|---|---|
| Recommended | 12 GB+ VRAM (8 GB with INT8 models, 4 GB with GGUF via Vulkan) | 16 GB+ RAM; bigger video models from 16 GB, with sound from 32 GB |
| Disk | ~10 GB for the program + 5–40 GB per model | ~1 GB app + ~10 GB for FLUX.2 Klein |

**Real timings from the WeChat review:**
- A 30-second rabbit short took about 50 minutes on an RTX 5060 Ti 16GB.
- A Mac mini M1 8GB took 38 minutes for three 4-second scenes.
- On 8GB, expect small images and silent clips; video with sound needs 32GB or more.

## Cautions

- **Model licences differ from the code.** The code is MIT, but each model has its own licence, shown in the app. ComfyUI (GPL-3.0) ships as a separate program. Check model terms before commercial use; for example, the FLUX 3 licence requires reviewing every image before publishing.
- **No built-in content filter.** Models are labelled censored, partly censored or uncensored. You are responsible for legal and licence compliance, and for consent when animating real people's photos.
- **An unsigned Windows installer** and a small project (one main author). Expect rough edges.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [FreeVideo](freevideo.md)
- [Openfield](openfield.md)
- [MiniMax H3](minimax-h3.md)
- [Agnes Video Generator](agnes-video-generator.md)
- [Local short-film pipeline on one 16 GB GPU](local-16gb-short-film-pipeline.md): Z-Image-Turbo → H3 in Tela (INT4, 4-step AnyFlow2, ~127 s/shot) → CosyVoice2; run jobs one at a time
- [Qwen-Image-2.1](qwen-image-2-1.md): one 7B model for text-to-image, multi-reference editing and transparent RGBA images (non-commercial Qwen Research License)

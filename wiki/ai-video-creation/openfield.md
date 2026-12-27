# Openfield

> Sources: AI Power Grid, openfield GitHub README and repository metadata, collected 2026-12-10
> Raw: [openfield-readme](../../raw/ai-video-creation/openfield-readme.md)
> Updated: 2026-12-27

## Overview

Openfield (AIPowerGrid/openfield, Python, MIT app code) is AI Power Grid's open-source short-video studio, built on **ComfyUI and open models**. It renders on your own GPU or on **Comfy Cloud**, through the official Comfy SDK. Its flagship flow is **Make the whole short** from a product photo:
1. FLUX.2 Klein places the real product into each shot.
2. LTX-2.5 animates the shots.
3. ACE-Step scores the cut.

The price is shown before every step. It is very new: 5 stars as of collection; created 2026-10-23. The README is candid that public release is still gated on a clean-machine user test.

## Features

- **Transform a video (OpenReshoot):** restyle your own footage while keeping its motion, timing and sound. Takes are 5, 10 or 15 seconds.
- **Whole-video restyle:** a 20 s to 120 s clip becomes back-to-back 10 s takes.
- **Beta features:**
  - Add an object
  - Swap the person (MiniMax H3 with a Character Swap LoRA)
  - Remove an object (SAM 3.1 + Wan MiniMax Remover)
  - New background
  - Bullet-time orbit
- **Change what they say:** dub with lip sync in one of ten languages.
- **Auto captions** with local Whisper.
- **Effect tiles** backed by trained LTX LoRAs.
- **Tools:** RIFE, BiRefNet, RealESRGAN, depth map and reframe.
- **Open in ComfyUI:** every finished take downloads as a ComfyUI bundle containing the exact API-format graph, inputs and model list.
- **Prompt helper:** uses a local Ollama model when one is present (default `phi4-mini`), otherwise Qwen3-VL on the video backend.

## Running it

- **Quick start:** `COMFY_API_KEY=... uv run openfield --cloud`. It needs uv, FFmpeg and a **paid Comfy Cloud plan**, and opens at `http://127.0.0.1:8793`.
- **Owned hardware:** set `COMFY_BASE_URL` and the backend defaults to the MOSS look engine.
- There are no silent fallbacks between cloud and owned paths, and nothing retries automatically. Interrupted jobs can be resumed with `aipg-cinema resume`.

## Agents

`openfield-mcp` is a stdio MCP server with five tools: `list_styles`, `transform_video`, `generate_shot`, `run_tool` and `job_status`. It only talks to a loopback studio, so the studio's limits, cost estimates and receipts apply, and each call sends exactly one request with no retries.

## Licence

The app code is MIT. Model weights keep their own terms, listed in MODELS.md. The Python package is named `aipg-cinema`.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [IV Studio](iv-studio.md)
- [MiniMax H3](minimax-h3.md)
- [NVAI-open](nvai-open.md): MIT local studio for Windows and Mac with character cards, image→3D and an MCP server

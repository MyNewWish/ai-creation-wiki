# 连镜 (Lianjing; zaylora/video-canvas)

> Sources: zaylora, video-canvas GitHub README (English), CHANGELOG and repository files, collected 2026-12-17
> Raw: [video-canvas-readme](../../raw/ai-video-creation/video-canvas-readme.md)
> Updated: 2026-12-22

## Overview

连镜 (Lianjing; repo zaylora/video-canvas, MIT) is a self-hostable, multi-user AI video workbench. Its pitch is "Got an idea? Make the video." It takes in a novel, a set of product images or a one-line idea, breaks it into characters and shots, and turns it into video one step at a time. Its three working surfaces:
- a short-drama studio
- a marketing studio
- an infinite node canvas with a built-in agent

The latest release is 0.8.5, from 2026-12-14. Its earliest changelog entry is 0.2.4, from 2026-10-09. There is a live demo at canvas.vbing.site, and most docs are in Chinese. The star count was not collected.

## What it does

- **Drama Studio.** Imports a long script or novel and writes a story outline and episode scripts. It manages characters, scenes and props as shared assets, and turns shots into video. A character's main image and voice carry automatically into every shot that uses that character. It also has a voice library.
- **Marketing Studio.**
  - You upload a product image, a model image and a reference video, then pick the platform, video model, aspect ratio and duration.
  - The AI lists the selling points and breaks the reference video into shots. It then writes a script that follows the reference, plus original creative scripts.
  - Prompts stay hand-editable. You can generate everything at once or regenerate a single video.
- **Infinite canvas.**
  - Text, image, video and audio nodes, where upstream output feeds downstream generation as a reference.
  - An in-canvas agent (小镜) that creates, edits and arranges nodes and searches the web, with undo.
  - Image outpainting and editing, video trimming and frame capture, and version history on every generation.
- **Extras.**
  - A 3D director's desk: mannequins, props and multiple cameras, with camera views exported back to the canvas as videos and first frames.
  - Chat-style generation on the home page.
  - A personal asset library.
- **CLI and agent skill (beta).** `video-canvas-cli` logs in with a device code. It covers canvases, models and credits, generation tasks, the canvas agent and runs. `vc skill install` installs a bundled skill into Claude Code, Codex and other terminal assistants. It needs Node 22.18+.

## Models

It ships more than 20 built-in protocol plugins:

| Type | Built-in plugins |
|---|---|
| Text | OpenAI, Anthropic |
| Image | OpenAI, OpenAI-compatible, Doubao (Volcengine Ark), Alibaba Bailian |
| Video | Sora, Google Veo, Doubao, Jimeng, Kling, Vidu, MiniMax Hailuo, Alibaba Bailian, xAI, New API gateway |
| Audio and music | Doubao (Volcengine speech), SunoAPI, Incho |

Atlas Cloud image and video channels were added in 0.8.5. A missing provider can be added by uploading a JS file that follows the plugin contract. Everything runs on hosted APIs: there is no local model support.

## Self-hosting and operations

- **Multi-user.** Accounts and credits: credits are frozen on submission, charged on success and refunded on failure or cancellation. There are online top-ups, usage records and audit logs. The first registered account becomes super admin.
- **Sandboxed provider plugins.** Each plugin runs in an isolated process with no network, file or timer access. Channel keys are stored encrypted and write-only, and the canvas agent is a separate service that holds no keys.
- **Storage.** Local disk by default; Alibaba Cloud OSS, Tencent COS, AWS S3 or Cloudflare R2 in production.
- **Deploy.** A one-line Docker script (`scripts/deploy.sh`), served on port 38080. Pass `--origin` when you access it by IP or domain. The README advises reading the script before piping it to bash. Every upgrade backs up the database first and rolls back on failure.
- **Stack:** a React + React Flow web app, a Go + Gin backend with PostgreSQL and Redis, a TypeScript + SQLite agent service, and a JS plugin-runner sandbox.

## Notes

- **Sponsor link.** The README promotes a sponsoring model-API reseller (GrooRoute Pro) with an affiliate sign-up link.
- **Nearest sibling:** [Open AI Canvas (影策)](open-ai-canvas.md), another MIT canvas workbench with a TypeScript frontend and Go backend. 连镜 adds multi-user credits and billing, sandboxed plugins and a terminal CLI and skill.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Open AI Canvas (影策)](open-ai-canvas.md)
- [Toonflow](toonflow-app.md)
- [Huobao Drama](huobao-drama.md)
- [OpenTV](opentv.md), an Apache-2.0 canvas workbench driven by your own coding agent
- [ComfyTV](comfytv.md): infinite canvas over ComfyUI with ~190 stages

# Toonflow

> Sources: HBAI-Ltd, Toonflow-app GitHub README and repository metadata, collected 2026-12-10; AI源来如此 (WeChat), 小说扔进去，短剧吐出来：这个开源 AI 工作台，连 3D 预演都帮你搭好, 2026-12-20 (with a README check at a 2026-12-20 commit)
> Raw: [toonflow-app-readme](../../raw/ai-video-creation/toonflow-app-readme.md); [2026-12-20-toonflow-novel-to-drama-3d-previs](../../raw/ai-video-creation/2026-12-20-toonflow-novel-to-drama-3d-previs.md)
> Updated: 2026-12-22

## Overview

Toonflow (HBAI-Ltd/Toonflow-app, TypeScript, MIT) is a free, open-source AI tool for short dramas, 漫剧 (comic dramas) and video. It combines script writing and storyboarding on an infinite canvas, 3D grey-box previs, and per-shot video generation, and can be deployed locally. It is the second most-starred repo in this topic: 24156 stars as of collection; created 2026-01-29. The UI supports 22 languages.

## Highlights

- **Workflow:** script and storyboard → characters and scenes → 3D grey-box previs → per-shot video generation → edit and download.
- **3D previs.** Paste a script to build sets, split it into shots and block movement automatically. The demo shows a large ancient-town set.
- **AI assistant.** Reads and writes the canvas directly, and supports **MCP and A2A**.
- **Models.** Built-in Seedance, Seedream, MiniMax and Wan, plus third-party APIs, local LLMs and ComfyUI.
- **Plugin market** for nodes, tools and skills.
- **Platforms:** Windows, macOS, Linux, Android and Docker.

## How it works (second source)

A WeChat article (AI源来如此) describes Toonflow from HBAI-Ltd (北京爱阿科技, site toonflow.net). It claims dramas made with Toonflow have reached millions to hundreds of millions of plays on 红果; that claim is not verified here.

- **Canvas as the project.** Script, characters, scenes, props, images and clips are all nodes, and edges carry the data. Changing one node doesn't re-run the whole film, and assets are reused through @ references. The README says 500 image nodes stay smooth on one canvas.
- **3D grey-box previs before generation.** Paste a script, and it splits shots by dialogue and blocks the characters in a 3D white-box set. You settle shots, positions and camera moves in cheap geometry first, then send the previs back to the canvas for paid video generation.

  The README lists:
  - 64 套 complete sets in four eras (ancient, Republican, modern, fantasy);
  - 8 万多件 3D assets, plus your own GLBs or AI-made shapes;
  - 13 种 weather and 5 种 lighting presets;
  - an example Jiangnan town of 1500 多件 objects.
- **Three-layer agent team (per public architecture write-ups).** A decision layer plans like a director; an execution layer writes, draws and composes shots; a supervision layer checks character drift, dialogue against picture, and pacing. Each layer can use a different model: a strong one to decide, cheap fast ones for batch generation. A community user turned a 4.8 万字 novel into 3 episodes, which the supervision layer graded "B+ 通过".
- **Consistency rules:**
  - character appearance is frozen into image assets, and shot prompts never describe looks;
  - multiple @ reference images are used per shot;
  - each clip is ≤15 秒;
  - lines over 20 字 force a shot split;
  - dialogue is copied verbatim;
  - characters on screen may not vanish.
- **Style and genre packs.** Per the article, the source has 11 套 art styles, each locking colours with a three-level palette, and 13 类 genre skills (xianxia, comedy, mystery, sweet romance, workplace…). I did not verify these counts: the article points to `data/skills/`, but the repo at collection keeps skills under `packages/`.
- **Models.** Besides the built-ins there is an official gateway, TF-Router, with partner-platform billing or bring-your-own-key.

### Deployment cautions

- **No authentication.** Single-machine mode uses a fixed port 3000, and the pages and API have no login. Restrict the port with a firewall, put an authenticated reverse proxy in front for public access, or use an SSH tunnel (`ssh -N -L 3000:127.0.0.1:3000 …`) for personal remote use.
- **Docker data.** Data lives in the `toonflowData` volume, and `docker compose down -v` deletes it.
- **Bun version.** Server installs need Bun and FFmpeg. The README now names Bun 1.4.5, where the article says 1.4.3.
- **Ongoing costs.** The tool is free, but image and video model APIs are paid. Final quality still depends on the connected models and how well you prepare prompts and assets.

## Licence

MIT. The README has a non-retroactive clause: users from before v1.0.8 stay on AGPL-3.0, and v1.0.8 ~ v1.1.8 stay on Apache-2.0 with additional terms.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [DramaClaw](dramaclaw.md)
- [Open AI Canvas (影策)](open-ai-canvas.md)
- [OpenTV / OpenDesign TV](opentv.md): another canvas workbench with 3D blockout and agent control
- [shuohao-skills](shuohao-skills.md): novel-to-storyboard skills with script-checked gates, including staging
- [Anima](anima.md): local 2B anime image model for ComfyUI

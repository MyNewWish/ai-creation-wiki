# 小说扔进去，短剧吐出来：这个开源 AI 工作台，连 3D 预演都帮你搭好

> Source: https://mp.weixin.qq.com/s/3IKU-mNb2hjMisSb5rkndw (WeChat article by AI源来如此)
> Collected: 2026-12-21
> Published: 2026-12-20

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim. A short check of the then-current README (commit 51faf98863adbcdfce8058bd8cf01cc772f4f53f, 2026-12-20) is appended.

## Facts from the article

- Toonflow by HBAI-Ltd (北京爱阿科技), site toonflow.net, MIT, thousands of stars on GitHub/Gitee, Gitee GVP certified. Claim: dramas made with it have reached millions to hundreds of millions of plays on 红果.
- Infinite canvas: script, characters, scenes, props, images and clips are nodes; edges are data flow; change one place without re-running the whole film; 500 个 image nodes on one canvas without lag; assets reusable via @ references.
- 3D grey-box previs: paste a script, it splits shots by dialogue and blocks character movement in a 3D white-box scene first. Example: a Jiangnan old town with 1500 多个 objects; 64 套 complete sets, 8 万多件 assets; weather, time and terrain switchable (day, dusk, night, rainy night). Value: settle shots, positions and camera moves in cheap geometry before paying for video generation, then send the previs back to the canvas.
- AI assistant reads and writes the canvas, supports MCP and A2A. From public architecture write-ups: three layers — decision (director: scenes, style, pacing), execution (crew: script, images, shots), supervision (QC: character drift, dialogue vs picture, pacing); each layer can use a different model. A community user turned a 4.8 万字 novel into 3 episodes; the supervision layer gave "B+ 通过".
- Character consistency: freeze appearance into image assets and never describe looks in shot prompts; multiple reference images via @ characters and scenes; unified style template.
- In source data/skills/ (per the article): 11 套 art styles (90s Japanese anime, 2D Chinese style, 3D anime render, Chinese cyberpunk, live-action realism…), each with a prefix.md locking colours with a three-level palette; 13 类 genre skills (xianxia, comedy, mystery, hot-blooded, sweet romance, urban workplace…) for narrative planning and shot tables. Rules: each clip ≤15 秒; lines over 20 字 force a shot split; dialogue copied verbatim; characters present may not vanish.
- Models: Seedance, Seedream, MiniMax, Wan built in; third-party APIs, local LLMs, ComfyUI; official model gateway TF-Router; partner platform billing or BYOK. Plugin market for nodes, tools, skills, local models.
- Install: desktop for Windows (Intel/ARM64), macOS (Apple silicon/Intel; allow in Privacy & Security or remove quarantine), Linux (.deb), Android (ARM64); Docker `docker compose up -d --build` then http://127.0.0.1:3000 — do not use `docker compose down -v`, which deletes the data volume; server: Bun 1.4.3 and FFmpeg, `bun install && bun run build:server && bun run start:server`. 22 种 UI languages.
- Cautions: fixed port 3000 and no login auth on pages or API — use an authenticated reverse proxy and firewall for public deployment, SSH tunnel for personal remote use; licence history AGPL-3.0 then Apache-2.0 with extra terms, now MIT with a non-retroactive clause; model APIs cost money; quality depends on models and preparation; content compliance is on the user.

## README check (commit 51faf98, 2026-12-20)

- The README badge and server section name Bun 1.4.5 (the article says 1.4.3).
- Confirms 64 套 complete sets in four categories (ancient, Republican era, modern, fantasy), 8 万多件 3D assets (import your own GLB or create shapes with AI), an example Jiangnan town of 1500 多件 objects, 13 种 weather and 5 种 lighting presets, 500 image nodes on screen smoothly.
- Single-machine mode uses fixed port 3000 with no separate login auth for pages and API; restrict the port by firewall or security group; personal remote use via `ssh -N -L 3000:127.0.0.1:3000`.
- Docker data lives in the named volume `toonflowData` mounted at `/app/data/`.

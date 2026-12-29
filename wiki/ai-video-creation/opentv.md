# OpenTV / OpenDesign TV (nexu-io/opentv)

> Sources: nexu-io, opentv GitHub README and repository files, collected 2026-12-17; AI导航 (WeChat), "OpenDesign TV：把短剧生产线搬上画布的开源 AI 影视工作台", 2026-12-17; 终将Ai行 (WeChat), GitHub突破1000 Star！开源AI短剧工作台OpenTV, 2026-12-18; AI老算盘 (WeChat), 刚开源就把 Higgsfield 和 LibTV 掀了，这个影视工作台有点东西。, 2026-12-16; 寅时三刻 (WeChat), "1千星开源！200套AI短剧漫剧工具", 2026-12-18
> Raw: [opentv-readme](../../raw/ai-video-creation/opentv-readme.md); [2026-12-17-opendesign-tv-open-source-ai-film-canvas](../../raw/ai-video-creation/2026-12-17-opendesign-tv-open-source-ai-film-canvas.md); [2026-12-18-opentv-1000-stars-codex-short-drama](../../raw/ai-video-creation/2026-12-18-opentv-1000-stars-codex-short-drama.md); [2026-12-16-opendesign-tv-reality-check-shipped-vs-roadmap](../../raw/ai-video-creation/2026-12-16-opendesign-tv-reality-check-shipped-vs-roadmap.md); [2026-12-18-opentv-200-templates-1062-stars](../../raw/ai-video-creation/2026-12-18-opentv-200-templates-1062-stars.md)
> Updated: 2026-12-29

## Overview

OpenTV (announced as **OpenDesign TV**) is an Apache-2.0, local-first AI film workbench from the OpenDesign team behind [OpenGame](../ai-game-creation/opengame.md). OpenDesign co-founder Tom Huang open-sourced it on 12 月 16 日. It targets short dramas, motion comics, AI films and ads.

It moves a whole short-drama production line onto an infinite canvas: script → scenes and shots → locked characters and style → keyframes → shot video → TTS, lip-sync and subtitles → local FFmpeg master. Each step is a node in a directed graph, so you can:
- branch an A/B version
- line up several takes of one shot side by side
- rerun only a broken segment, leaving the rest untouched

The defining choice is **bring your own agent**. The canvas comes from an MCP server, and the UI is only a visual layer over it. Coding agents such as Codex, Claude Code, DeepSeek DSH and WorkBuddy build and run the graph themselves, on the same project state a human sees. The README says it works with 22 local agents. It runs as an Electron desktop app or in the browser at `127.0.0.1:41730`.

## Production pipeline

- **Consistency locks.** Character and style locks are injected into every later image and reference-frame video, so one face holds across twenty shots.
- **3D blockout.** Shots that need fixed space get a white-box first through **[Sculta](../ai-3d-and-motion/sculta.md)**: a few lines yield a watertight `.glb` plus front, side, top and isometric views, which keeps shot/reverse-shot perspective consistent. Sculta is a separate GPL-3.0 npm package called as a subprocess, so the boundary with OpenTV's Apache-2.0 code stays clear. The announcement's "built-in Rust Blender" really means Sculta.
- **Mastering.** FFmpeg masters to 9:16 or 16:9 1080p on your machine, with SRT subtitles, and no cloud queue.
- **Localisation.** One storyboard can spin out multi-language dubs, lip-sync and subtitles for ReelShort, DramaBox, 红果 and TikTok without reshooting.
- **Templates.** The README advertises 210+ remixable templates and skills such as `opentv-director`, `opentv-short-drama`, `opentv-comic-drama` and `opentv-3d-sculta`. The `skills/` folder held 18 skill folders at collection.

## Models and cost

- **Bring your own keys.** Use your own API keys (AtlasCloud, Fal, WaveSpeed, OpenRouter…), or sign in to OpenDesign Go for at-cost billing.
- **Presets.** There are 52 curated presets across video, image, voice and text, among them [MiniMax H3](minimax-h3.md), HappyWan, MAGI-2, Seedance 2.5, Nano Banana 3 and Gemini TTS. You pay each provider's per-second or per-image price directly, not platform credits.

Cost of one 60-second episode, in model calls only (no rework, no labour):

| Setup | Cost per episode |
|---|---|
| Cloud flagships (Runway / Artlist) | $25–$50+ |
| Closed canvas studios (Higgsfield / OpenArt / LibTV) | $15–$25+ (the article quotes $15–50) |
| Seedance 2.5 flagship baseline | about $8.50 |
| OpenTV standard mix (HappyWan, MAGI-2) | about $3.00–$5.10 |
| OpenTV 1/10-cost mix (MiniMax H3 + Nano Banana 3) | about $1.50–$3.50 |

The "10× cheaper" claim compares the cheapest mix with closed studios. A launch-day review (AI老算盘) checked this table and found that it adds up at the cloud-API level: the savings come from BYOK with no platform markup, plus parallel jobs across several keys. A local MiniMax H3 / ComfyUI runtime at $0 per second is still on the roadmap.

> **Status: Disputed**
> The 2026-12-17 WeChat article (and the 12月16日 launch-day review) says 41 MCP tools, 600+ models and 17 skills. The README collected the same day (commit of 2026-12-17) says 49 MCP tools and 631+ models, and the repo holds 18 skill folders, of which the README's roadmap table calls "3 built-in Skills" shipped today. The project is moving fast; prefer the README figures. A second WeChat article (终将Ai行, 12月18日) also cites 49项 MCP tools and 210多个模板 from the latest official material, which supports the README figures.

## Agent integration

- **Setup.** `npm run setup -- --host codex` (or `claude`, `agy`, `cursor`, `opencode`, `workbuddy`, `deepseek`) configures the host, installs the skills and verifies the MCP handshake.
- **Transports.** MCP runs over managed stdio or Streamable HTTP at `http://127.0.0.1:41730/mcp`. Long renders get a `tool_timeout_sec = 1200` setting.
- **What the agent can do.** The tools cover projects, canvases, nodes, runs, 3D blocking, and more. An agent can take a one-line brief (for example, a 9:16 mystery short with locked characters, five shots, voice and subtitles), then build and run the nodes itself.
- **Running from source.** Needs Node.js ≥ 22.19.0 and FFmpeg/FFprobe.

## Caveats

- **Shipped today vs. roadmap.** The launch-day review read the README's "Shipped Today vs. Roadmap" table, which the README itself confirms:
  - Only 4 built-in templates ship today, plus Save Any Canvas and `.opentv.zip`. The TOP 100 drama, comic and ad templates are roadmap items, even though the README advertises 210+ templates.
  - Today's dedicated LLM nodes are `text`, `script` and `director`.
  - GPT-6.3 Astra frame reading and Sculta/Blender blockout *rendering* are listed as in progress. However, the README also lists the `opentv-3d-sculta` skill and `opentv_build_3d_sculta` MCP tools, so some Sculta blocking appears to exist already.

  The review's advice: worth installing as a local scheduler if you already run a short-drama pipeline with a coding agent and API keys; beginners should wait a couple of weeks.
- **Launch-day state.** On release day the repo had 89 stars and an empty Issues list. The marketing claims 48 小时 and 25 万行代码, so expect early bugs. The review links the repo as `nexu-io/opendesign-tv`; the README was collected from `nexu-io/opentv`.
- **Packaging.** Native installers exist for macOS (Apple silicon and Intel) and Windows.

- **Adoption.** As of 12月18日 the repo had passed 1000 GitHub stars, per 终将Ai行. Another post counted 1,062 stars four days after the repo was created. At the 2026-12-25 check it had **2547 stars and 502 forks**, and the last push was on 2026-12-25.
- **Install from Releases.** For serious multi-episode work, use the desktop installers (.exe / .dmg) from Releases. Building from source needs Node 22 + FFmpeg.
- **Not free, not one-click.** Video model calls, agent quotas and local hardware all cost money, and script, taste and production experience still decide quality. That article suggests starting with a 15至30秒 original short to check character consistency, image quality and real cost before a full drama.
- **Marketing claims.** The README pitches it as an open-source alternative to Higgsfield and LibTV that cuts video cost 10× and ships million-view hits and $100K dramas. The WeChat article notes that Higgsfield and LibTV remain closed SaaS, so this is an open implementation of similar features, not an open-sourcing of them. Views and revenue depend on platforms, not the tool.
- **Many roadmap items.** Local $0 generation, the Skill Marketplace, plugins for importing scripts and GPT-6.3 Astra frame reading are all listed as in progress.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [OpenGame](../ai-game-creation/opengame.md), the same team's game agent
- [Sculta](../ai-3d-and-motion/sculta.md)
- [连镜 (video-canvas)](video-canvas.md), another canvas workbench for short dramas
- [Toonflow](toonflow-app.md)
- [MiniMax H3](minimax-h3.md)
- [shuohao-skills](shuohao-skills.md): agent skills from novel to H3/Seedance storyboard packs
- [ComfyTV](comfytv.md): TapNow/LibTV-style canvas that lives inside ComfyUI (GPL-3.0, 51-tool MCP)
- [closerAI flowStudio Pro](closerai-flowstudio-pro.md): closed vendor workstation with a similar canvas-plus-agent pitch
- [MAGI-2-ComfyUI](magi-2-comfyui.md): run the 482B MAGI-2 audio-video model locally at ~8 GiB VRAM by NVMe expert streaming (non-commercial licence)

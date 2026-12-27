# OpenGame (nexu-io)

> Sources: nexu-io / OpenDesign, nexu-io/opengame GitHub README and repository metadata, collected 2026-12-10; AI愚人众 (WeChat), "开源一人游戏工作室三选一", 2026-12-05
> Raw: [opengame-readme](../../raw/ai-game-creation/opengame-readme.md); [ai-yuren-three-way-pick](../../raw/ai-game-creation/2026-12-05-open-source-one-person-game-studio-three-way-pick.md)
> Updated: 2026-12-27

## Overview

OpenGame (nexu-io/opengame, Apache-2.0, TypeScript) calls itself "the first open-source Super Game Agent". It turns a local coding agent (Claude Code, Codex, DeepSeek Harness, pi and many others) into a game studio through:
- an entry **Skill**
- a local **stdio MCP server** that gives the agent game-engineering tools
- a local **Game Studio** web app

Its focus is remixing proven templates. Games are then put through automated QA and published to mini-game platforms or exported as playable ads. It is built by the OpenDesign team and shares OpenDesign's model gateway and MCP contracts. The repo was created 2026-11-25.

## Setup

- **One prompt.** Paste an instruction pointing your agent at `docs/opengame-setup.md`.
- **Skill.** `npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame`. This entry Skill routes into the `openmotion-game` workflow and its 18 reference handbooks.
- **Studio.** Clone with Git LFS smudging skipped, then run `npm ci`, `npm run build:studio` and `npm start`. Requires Node.js 22.18+.
- **MCP.**
  - Point any MCP client at `mcp.ts`, run under node with `--experimental-strip-types`.
  - Keep `MOTION_DATA_DIR` outside the git checkout, so games, generated assets and provider keys stay separate from the source.
- It claims support for 22 local agents, including Claude Code, Codex CLI, Cursor Agent, Gemini CLI, OpenCode, Pi, Aider and Devin.

## Game-as-Code templates

- It ships 25 built-in playable templates under `templates/games/`, built in HTML5, Canvas or Three.js. Each template comes with:
  - `index.html`
  - a deterministic `logic.js`
  - design docs (`design/plan.md`, `style.md`, `assets.csv`, `verification.md`)
- Templates come in 16:9 landscape and 9:16 portrait formats; the portrait ones target mini-games and playable ads.
- **Remix** forks a template into an editable draft. **Re-style** swaps characters, art and music while keeping the physics and win/loss rules.

## MCP tools and QA loop

There are 12 `openmotion_game_*` tools:
- create, get, read_file, write_files
- update_meta, validate, simulate, playtest
- capture_cover, trailer, set_status, publish

Two more cover media and assets (`openmotion_media_use`, `openmotion_assets_use`). Source checkouts default to a 15-tool "OpenDesign Kernel v2" (`opendesign_*`) and still accept the legacy names.

Before a game counts as **ready**, it goes through:
1. **Validate:** static checks plus a 50-tick smoke test.
2. **Simulate:** a 3-tier deterministic balance simulation. A skilled `reference` route must win, a weak route must struggle, and an `idle` player must lose.
3. **Playtest:** headless Chromium with 1–4 clients, including a `390×844` mobile layout check and zero console errors.
4. **Cover capture:** a `1280×720` image.
5. **Trailer:** an MP4 of about 19 seconds.

## Assets (bring your own key)

A **Model Gateway** connects your own provider keys for:
- images: GPT Image, Seedream, Nano Banana, FLUX
- music: ElevenLabs Music, Suno
- voice: ElevenLabs, BytePlus TTS
- video: Wan, Seedance

Every asset layer has a zero-key fallback: procedural sprites, Web Audio synthesis, or procedural Three.js geometry.

## Publishing and monetisation

- **Game platforms (9):** WeChat, Douyin and QQ Mini Games, TapTap (agent-guided through the official `@taptap/cli`), CrazyGames, Xiaohongshu, Douyin Interactive Space, Telegram and itch.io.
- **Playable ads:** 9:16 exports for 9 ad networks: AppLovin, Google Ads, Unity, Meta, TikTok / Pangle, Mintegral, Moloco, Liftoff and generic MRAID.
- **Other:** a local market and an OpenDesign Cloud web share link.

## Built on

- HeyGen Hyperframes (the Studio editor and trailer rendering)
- Three.js, vendored
- GameFactory-3A runtime kits
- KayKit CC0 characters
- Higgsfield AI Skills (game craft handbooks)
- Cocos Creator / Cocos Engine, credited as the "Open-source game engine runtime powering offline-playable mini-game templates"

## Claims to treat with caution

- The marketing is heavy: "Ship Your First $100K Game", and "AAA-Grade 3D".
- The GitHub description promises "Unity & Unreal" support and "100+ viral games to remix", but the README body documents 25 built-in templates. Its tech-stack table lists only HTML5, Canvas and Three.js, with no Unity or Unreal integration.
- The README also promotes the paid OpenDesign Go model subscription.
- A third-party review (AI愚人众, 2026-12-05) checked the README template list and agrees: all 25 built-in templates are HTML5/Three.js projects. It reads "Unity & Unreal" as turning your coding agent into a full-stack game studio, not exporting Unity projects.
- The same review found the releases API returned 0 releases. The README admits the project is still early.
- On mini-game publishing, packaging and upload can be automated: WeChat gets auto-packaging plus a three-step wizard with QR preview, and Douyin and QQ get a guided DevTools flow. Business qualifications, software copyright and review remain the developer's job.

## Repository facts (as of collection)

- 6606 stars; created 2026-11-25; last push 2026-12-10; Apache-2.0.

## See Also

- [Game-Anything](game-anything.md)
- [OhMyGame](ohmygame.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Cocos Engine](../game-engines/cocos-engine.md)
- [OpenMontage](../ai-video-creation/openmontage.md), which also builds on HyperFrames for video composition
- [3AGameFactory-Motion](../ai-3d-and-motion/3agamefactory-motion.md), OpenDCAI's agentic rigging and motion framework from the GameFactory-3A repo
- [OpenTV](../ai-video-creation/opentv.md), the same team's AI film workbench
- [Where a solo AI-made game earns money](../game-design-cases/four-platforms-for-solo-ai-games.md), the economics of the WeChat and web-portal routes it publishes to
- [Gamer (miHoYo)](gamer-mihoyo-game-agent.md): real-time vision-language-action agent playing Honkai: Star Rail quests from pixels, with sparse reasoning and memory summaries
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md): the @MarkBaii list mapped to wiki pages, grey-box-first advice

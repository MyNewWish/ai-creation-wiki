# OpenGame (nexu-io/opengame README)

> Source: https://github.com/nexu-io/opengame
> Collected: 2026-12-10
> Published: Unknown

## Repository metadata (GitHub API, as of collection)

- Repository: nexu-io/opengame
- Description: The Super Game Agent — ship your first $100K game with AI. Unity & Unreal for 20+ coding agents (Claude Code, Codex, DeepSeek) with 100+ viral games to remix. Publish 3D & mini-games to TapTap, WeChat, Douyin, Telegram & itch.io, and playable ads to 9 networks (AppLovin, Meta, TikTok & more).
- Homepage: none
- Primary language: TypeScript
- GitHub license detection: Apache-2.0
- Default branch: main
- Stars: 6606
- Created: 2026-11-25
- Last push: 2026-12-10
- Topics: agent-skills, ai-agents, ai-game-generator, claude-code, codex, deepseek, deepseek-harness, dsh, game-development, game-engine, indie-game, local-first, mcp, mini-games, playable-ads, threejs, unity, unreal-engine, vibe-coding, wechat-minigame

## README

<p align="center"><img src="docs/readme/opengame-logo.svg" width="400" alt="OpenGame"></p>

<p align="center"><strong>The First Super Game Agent — Ship Your First $100K Game</strong></p>

<p align="center"><a href="#quick-start">Quick Start</a> · <a href="#agent-wall">Agents</a> · <a href="#showcase">Playable Templates</a> · <a href="#features">Why OpenGame</a> · <a href="#publish-monetize">Publish &amp; Monetize</a> · <a href="#technical-guide">Setup &amp; MCP</a> · <a href="#community">Community</a></p>

**English** · [简体中文](https://github.com/nexu-io/opengame/blob/main/README.zh-CN.md) · [日本語](https://github.com/nexu-io/opengame/blob/main/README.ja.md)

# Introducing OpenGame

OpenGame is **the first open-source Super Game Agent** — turning **DeepSeek (DSH)**, **Claude Code**, **Codex**, or any of your local coding agents into an AI Unreal Engine / Unity and full-stack game studio. Go from a single idea to **AAA-grade 3D worlds** or **monetization-ready viral mini-games** in one end-to-end pipeline.

- 🚀 **Build AAA-Grade 3D Games with Your Agent.** Drive full-stack 3D gameplay, art, music, and voice straight from **DeepSeek (DSH)**, **Claude**, **Codex**, or **Gemini** — from one prompt to playable 3D action, racing, and open-world games.
- 🎮 **One-Click Remix & Re-style Any Game.** Start from **25 built-in playable templates** (3D, voxel, anime, pixel & 9:16 hits) with full editable source — keep proven mechanics while swapping characters, worlds, and art styles in minutes.
- 💰 **Ship Your First $100K Game: Create → Verify → Monetize.** Automated logic checks, balance simulation, headless playtesting, covers, and gameplay trailers — publish to **9 game platforms** (including **TapTap** Agent-guided via official CLI, **CrazyGames** Basic & SDK v3 Full Launch, **WeChat / Douyin / QQ Mini Games**, **Xiaohongshu**, **Telegram**, and **itch.io**) or export **9:16 Playable Ads** for **9 ad networks** (AppLovin, Google Ads, Unity, Meta, TikTok / Pangle, Mintegral, Moloco, Liftoff & MRAID).
- 🔓 **Full-Stack Open Source (BYOA + BYOK).** Code, art, video, music, voice, SFX, and Three.js 3D are all open source — plug in your favorite [local agent](#agent-wall) and own API keys, or connect [OpenDesign Go](https://go.open-design.ai/?utm_source=github&utm_medium=referral&utm_campaign=opengame&utm_content=readme_en) (Black Friday lowest-ever discount, with free access to **DeepSeek V4.1 Flash**, **Seedream**, and more).

<a id="quick-start"></a> <a id="快速开始"></a>

## ⚡ Quick Start

### 1. Give one prompt to your local Agent

Paste this instruction into **DeepSeek TUI / Harness**, **Claude Code**, **Codex**, **WorkBuddy**, **Cursor**, **Gemini CLI**, or any of the [22 supported local agents](#agent-wall):

```text
Follow https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md to connect OpenGame to this agent and open the Game Studio template gallery.
```

### 2. Install the Main OpenGame Skill with Skills CLI

Install the main `opengame` entry Skill (which guides local setup and routes into `openmotion-game` + 18 game craft, 3C, animation, playable-ad, and QA reference handbooks) with the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame
```

> Installing the Skill copies the OpenGame entry instructions into your agent (you can also install `--skill openmotion-game` directly). Complete the local Studio & MCP setup below so your agent can call the 12 `openmotion_game_*` tools and open Game Studio.

### 3. Run OpenGame Studio locally from source

Requires **Git**, **Git LFS**, **npm**, and **Node.js 22.18+** (CI pins Node.js 26.11.1). Browse the catalog immediately after startup. Playing or remixing a template downloads its assets on first use. Tidebreaker works offline.

```sh
git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git
cd opengame
git lfs install --local --skip-smudge
npm ci
npm run build:studio
npm start
```

<a id="agent-wall"></a>

**Works with 22 local agents (BYOA)** · [Choose your agent](#choose-agent)

<p align="center"><a href="#choose-agent"><picture><source media="(max-width: 600px)" srcset="docs/readme/agents/local-agents.mobile.png"><img src="docs/readme/agents/local-agents.png" width="100%" alt="WorkBuddy, Codex CLI, Claude Code, OpenCode, Hermes, Antigravity, Gemini CLI, Grok Build, Kimi CLI, Cursor Agent, Qwen Code, Qoder CLI, GitHub Copilot, Pi, Kiro CLI, Kilo, Mistral Vibe, DeepSeek TUI, Reasonix, Aider, Devin, Trae CLI"></picture></a></p>

<a id="showcase"></a>

## 🕹️ Playable Game Templates & Showcase

OpenGame ships with **25 ready-to-play games** right inside [`templates/games/`](https://github.com/nexu-io/opengame/blob/main/templates/games/) — complete with playable HTML5 / Three.js source, artwork, controls, and localization. Play them locally in Game Studio, **Remix** any title with one click, or **Re-style** it into your own IP, theme, or brand.

### 3D, Voxel & Action Games (16:9)

<table width="100%">
<tr>
<td width="50%" valign="top">
<strong>Tidebreaker</strong> · <code>3D · Racing · Three.js</code><br>
Race a speedboat through a storm-lashed archipelago, jump wave crests, dodge reefs, and beat the tide across eight checkpoints.<br>
<a href="templates/games/tidebreaker/">Inspect source &amp; DESIGN.md →</a>
</td>
<td width="50%" valign="top">
<strong>Starlight Bastion</strong> · <code>Voxel · Shooter · Upgrades</code><br>
Defend a luminous crystal against five escalating waves of voxel invaders, choosing roguelite upgrades between waves.<br>
<a href="templates/games/starlight-bastion/">Inspect source &amp; DESIGN.md →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Skyline Courier</strong> · <code>3D · Platformer · Cyberpunk</code><br>
Run, leap, and wall-kick across rain-soaked cyberpunk skyscrapers to deliver three final parcels in 90 seconds.<br>
<a href="templates/games/skyline-courier/">Inspect source &amp; DESIGN.md →</a>
</td>
<td width="50%" valign="top">
<strong>Neon Drift</strong> · <code>3D · Racing · Cyberpunk</code><br>
Weave through rain-slick neon highway traffic, chain near-misses to recharge boost, and chase a new distance record.<br>
<a href="templates/games/neon-drift/">Inspect source →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Comet Guard</strong> · <code>Shooter · Space</code><br>
Pilot an orbital interceptor in a painted starfield, shatter molten comets, and defend the station through escalating waves.<br>
<a href="templates/games/comet-guard/">Inspect source →</a>
</td>
<td width="50%" valign="top">
<strong>Harbor Skirmish</strong> · <code>3D FPS · Grapple &amp; Slide</code><br>
A stylized 3D first-person shooter on a curved island with double-jump, slide, dash, and grappling-hook mobility.<br>
<a href="templates/games/harbor-skirmish/">Inspect source →</a>
</td>
</tr>
</table>

### Stylized, Narrative & Atmospheric Games (16:9)

<table width="100%">
<tr>
<td width="50%" valign="top">
<strong>Glyph Garden</strong> · <code>Anime · Puzzle · Fantasy</code><br>
Trade moonlit petals and trigger cascading combo blooms to reach 2,200 points in 24 moves.<br>
<a href="templates/games/glyph-garden/">Inspect source →</a>
</td>
<td width="50%" valign="top">
<strong>Lantern Hop</strong> · <code>Pixel · Platformer · Fantasy</code><br>
Guide a scarf-wearing pixel fox across layered moonlit rooftops, double-jumping gaps and collecting glowing paper lanterns.<br>
<a href="templates/games/lantern-hop/">Inspect source →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Lighthouse Log</strong> · <code>Anime · Visual novel · Survival</code><br>
Keep a coastal lighthouse burning through seven stormy nights, rationing fuel and making impossible radio choices.<br>
<a href="templates/games/lighthouse-log/">Inspect source →</a>
</td>
<td width="50%" valign="top">
<strong>Last Light</strong> · <code>Horror · Atmospheric</code><br>
Search an abandoned school for three keys before your torch dies while keeping the pursuing shade pinned in your beam.<br>
<a href="templates/games/last-light/">Inspect source →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Night Train Letters</strong> · <code>Visual novel · Branching Narrative</code><br>
Three unsent letters on a rain-soaked night train to the sea — an intimate branching narrative built in pure HTML.<br>
<a href="templates/games/night-train/">Inspect source →</a>
</td>
<td width="50%" valign="top">
<strong>Stack the Moon</strong> · <code>Casual · One-Tap Arcade</code><br>
Build a moonlit observatory above the clouds one timed stone at a time; chain perfect landings to widen your tower.<br>
<a href="templates/games/stack-the-moon/">Inspect source →</a>
</td>
</tr>
</table>

### Viral Portrait Mini-Games & Playable Ads (9:16)

Built for mobile thumbs, instant first-frame engagement, short high-retention loops, and **mini-game / playable-ad monetization**:

<table width="100%">
<tr>
<td width="50%" valign="top">
<strong>Gate Legion</strong> · <code>9:16 · Gate Runner</code><br>
Lead your squad through <code>+10</code> / <code>×2</code> arithmetic gates and clash with the final boss army.<br>
<a href="templates/games/gate-legion/">Inspect source →</a>
</td>
<td width="50%" valign="top">
<strong>Pin Rescue</strong> · <code>9:16 · Pull-the-Pin Puzzle</code><br>
Pull pins to mix water and lava into stone, clear hazards, and deliver gold across five stages.<br>
<a href="templates/games/pin-rescue/">Inspect source →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>Sky Runner</strong> · <code>9:16 · 3D Lane Runner</code><br>
Swipe lanes, collect coins, dodge drones, and boost through an accelerating neon skyway.<br>
<a href="templates/games/sky-runner/">Inspect source →</a>
</td>
<td width="50%" valign="top">
<strong>Slime Swell</strong> · <code>9:16 · Grow &amp; Devour .io</code><br>
Swallow street objects, grow bigger than buildings, and outrank three rival slimes in 60 seconds.<br>
<a href="templates/games/slime-swell/">Inspect source →</a>
</td>
</tr>
</table>

<details>
<summary><strong>Browse all 25 built-in playable game templates</strong></summary>

| Game | Genre | Style | Format | Summary | Source |
| --- | --- | --- | --- | --- | --- |
| **Castle Crush** | Casual | Anime | 9:16 Portrait | Slingshot physics siege across four timber-and-stone stages | [castle-crush](https://github.com/nexu-io/opengame/blob/main/templates/games/castle-crush/) |
| **Comet Guard** | Shooter | Minimal | 16:9 Landscape | Orbital interceptor defending a starfield station from molten comets | [comet-guard](https://github.com/nexu-io/opengame/blob/main/templates/games/comet-guard/) |
| **Drift Dash** | Racing | Voxel | 9:16 Portrait | One-thumb retro circuit drifting against three AI rivals | [drift-dash](https://github.com/nexu-io/opengame/blob/main/templates/games/drift-dash/) |
| **Gate Legion** | Casual | Pixel | 9:16 Portrait | Viral arithmetic-gate squad multiplier & boss clash | [gate-legion](https://github.com/nexu-io/opengame/blob/main/templates/games/gate-legion/) |
| **Glyph Garden** | Casual | Anime | 16:9 Landscape | Cascading fantasy match-3 bloom puzzle | [glyph-garden](https://github.com/nexu-io/opengame/blob/main/templates/games/glyph-garden/) |
| **Harbor Skirmish** | Shooter | 3D | 16:9 Landscape | Stylized 3D FPS with double-jump, slide, dash, and grapple | [harbor-skirmish](https://github.com/nexu-io/opengame/blob/main/templates/games/harbor-skirmish/) |
| **Jingyang Ridge** | Casual | Anime | 16:9 Landscape | Ink-wash martial arts boss duel — read tells, dodge lanes, punish | [jingyang-ridge](https://github.com/nexu-io/opengame/blob/main/templates/games/jingyang-ridge/) |
| **Lane Turret** | Shooter | Pixel | 9:16 Portrait | Auto-turret wave defense with upgrade cards | [lane-turret](https://github.com/nexu-io/opengame/blob/main/templates/games/lane-turret/) |
| **Lantern Hop** | Platformer | Pixel | 16:9 Landscape | Moonlit rooftop fox endless double-jump runner | [lantern-hop](https://github.com/nexu-io/opengame/blob/main/templates/games/lantern-hop/) |
| **Last Light** | Horror | Minimal | 16:9 Landscape | Flashlight survival escape through an abandoned school | [last-light](https://github.com/nexu-io/opengame/blob/main/templates/games/last-light/) |
| **Lighthouse Log** | Visual novel | Anime | 16:9 Landscape | Seven stormy nights of fuel rationing & branching radio choices | [lighthouse-log](https://github.com/nexu-io/opengame/blob/main/templates/games/lighthouse-log/) |
| **Merge Bakery** | Casual | Anime | 9:16 Portrait | Bake, merge pastries, and clear timed customer orders | [merge-bakery](https://github.com/nexu-io/opengame/blob/main/templates/games/merge-bakery/) |
| **Neon Drift** | Racing | 3D | 16:9 Landscape | Rain-slick synthwave highway traffic weaving & boost | [neon-drift](https://github.com/nexu-io/opengame/blob/main/templates/games/neon-drift/) |
| **Night Train Letters** | Visual novel | Minimal | 16:9 Landscape | Intimate branching story of three unsent letters on a night train | [night-train](https://github.com/nexu-io/opengame/blob/main/templates/games/night-train/) |
| **Periscope Depth** | Shooter | Minimal | 16:9 Landscape | Submarine patrol: torpedo carriers on periscope, dodge sonar depth charges | [periscope-depth](https://github.com/nexu-io/opengame/blob/main/templates/games/periscope-depth/) |
| **Pin Rescue** | Casual | Minimal | 9:16 Portrait | Pull-the-pin lava, water, and gold physics puzzles | [pin-rescue](https://github.com/nexu-io/opengame/blob/main/templates/games/pin-rescue/) |
| **Rooftop Roast** | Casual | Minimal | 16:9 Landscape | Brandable café promo drone game — edit one `SHOP` object to rebrand | [rooftop-roast](https://github.com/nexu-io/opengame/blob/main/templates/games/rooftop-roast/) |
| **Sky Runner** | Racing | 3D | 9:16 Portrait | Cyberpunk 3D hoverboard lane runner with coins & boost | [sky-runner](https://github.com/nexu-io/opengame/blob/main/templates/games/sky-runner/) |
| **Skyline Courier** | Platformer | 3D | 16:9 Landscape | 3D rooftop parkour & wall-kicks against a 90-second timer | [skyline-courier](https://github.com/nexu-io/opengame/blob/main/templates/games/skyline-courier/) |
| **Slime Swell** | Casual | Minimal | 9:16 Portrait | City-devouring growth arena against three rival slimes | [slime-swell](https://github.com/nexu-io/opengame/blob/main/templates/games/slime-swell/) |
| **Sort Stack** | Casual | Minimal | 9:16 Portrait | Five-stage ring-sorting logic puzzle with undo | [sort-stack](https://github.com/nexu-io/opengame/blob/main/templates/games/sort-stack/) |
| **Stack the Moon** | Casual | Minimal | 16:9 Landscape | One-tap moonlit observatory tower stacker | [stack-the-moon](https://github.com/nexu-io/opengame/blob/main/templates/games/stack-the-moon/) |
| **Starlight Bastion** | Shooter | Voxel | 16:9 Landscape | Five-wave crystal defense with roguelite upgrades | [starlight-bastion](https://github.com/nexu-io/opengame/blob/main/templates/games/starlight-bastion/) |
| **Tidebreaker** | Racing | 3D | 16:9 Landscape | Storm archipelago 3D speedboat racing & wave jumps | [tidebreaker](https://github.com/nexu-io/opengame/blob/main/templates/games/tidebreaker/) |
| **Tilt Temple** | Casual | 3D | 9:16 Portrait | 3D floating labyrinth — tilt, collect the key, reach the portal | [tilt-temple](https://github.com/nexu-io/opengame/blob/main/templates/games/tilt-temple/) |

</details>

<a id="features"></a>

## ✨ Why OpenGame

### 1. One-Click Remix & Re-style — Powered by Game-as-Code

Building a polished game from a blank prompt is hard for any model. OpenGame solves this by separating **verified game engineering** from **theme, art direction, and content**:

- **Every game is clean, inspectable source**: `index.html`, deterministic `logic.js`, vendored Three.js for 3D titles, plus structured design docs (`design/plan.md`, `design/style.md`, `design/assets.csv`, `design/verification.md`).
- **Remix in one click**: Click **Remix** on any of the 25 templates in Game Studio (or ask your agent to remix it) to fork an owned, editable draft with full controls, tuning knobs, and automated test hooks already wired up.
- **Re-style into any universe**: Swap genre dressing, characters, palette, sprites, textures, and music without breaking physics or win/loss rules — ideal for fast iteration with affordable models like **DeepSeek**, or pushing AAA-grade 3D & shader ambition with **Claude Fable 5.2**, **Opus**, **Codex**, and **Gemini**.

**Try these prompts in your connected Agent:**

```text
# 1. One-click Remix & Re-style (great for DeepSeek / fast models)
Use openmotion-game to remix the "Lantern Hop" template into a cyberpunk rain-city cat runner. Keep the double-jump physics and endless scoring loop, replace the fox and lanterns with a neon cyber-cat and holo-batteries, generate new key art and synthwave BGM, then validate, playtest, and capture a fresh cover.
```

```text
# 2. Build a 9:16 Playable Ad ready for mobile campaigns
Use openmotion-game to create a portrait 9:16 playable ad (playableAd: true) for a medieval tower-defense mobile game: instant first-frame interaction with a hand tutorial, a 25-second escalating wave battle, and an end card with an App Store / Google Play CTA. Validate, simulate, playtest at 390x844, and bundle as a single-file HTML.
```

```text
# 3. Original 3D Game from Scratch (great for Claude Fable 5.2 / Opus / Codex / Gemini)
Use openmotion-game to create a 3D wuxia boss-duel game (style: "3d") set on a misty bamboo cliff at dusk. Include parry timing, dodge i-frames, stamina management, and two boss phases. Run 3-tier simulation, headless Chromium playtest, capture a 1280x720 cover, and record a gameplay trailer.
```

<a id="model-wall"></a>

### 2. Full-Stack Multimodal Game Creation (BYOK)

A real game needs more than code — it needs key art, character sprites, seamless 3D textures, music loops, voice lines, and crisp sound effects. OpenGame's **Model Gateway** wires multimodal generation directly into the game project while keeping your API keys local and separate from game source.

<p>

| Game Asset Layer | Recommended Models (when configured in Model Gateway) | Zero-Key / Built-in Fallback |
| --- | --- | --- |
| **🖼️ Key art, portraits, sprites & textures** | `GPT Image 2.6` (edits & transparent PNGs), `Seedream 5.5` / `5.0 Flash`, `Nano Banana 2`, `FLUX`, `Codex Image` | Crisp procedural Canvas/SVG sprites & procedural textures |
| **🎵 Background music (menu, stage, boss)** | `ElevenLabs Music v2` (`no vocals` loops), `Suno v4` | Procedural Web Audio synthesized soundtrack |
| **🎙️ Character voice & announcer lines** | `ElevenLabs v3` (English & multilingual), `BytePlus TTS 2` (Chinese), `Kokoro` | Styled dialogue captions & subtitle UI |
| **🎬 Intro cutscenes & motion clips** | `Wan 2.7`, `Seedance 2.5` (short I2V clips) | In-engine animated intro camera & title sequence |
| **🔊 Impact SFX (hits, jumps, coins, UI)** | Synthesized directly in game code via the Web Audio API | Same (zero latency, zero external files) |
| **🧊 3D scenes & models** | Vendored **Three.js** + bundled CC0 kits + reserved 3D gateway slot (auto-discovered when connected) | Procedural Three.js geometry, lighting & shaders |

> OpenGame charges no software subscription for the local open-source stack. Use your own provider keys in **Model Settings**, connect [OpenDesign Go](https://go.open-design.ai/?utm_source=github&utm_medium=referral&utm_campaign=opengame&utm_content=readme_en) for unified multi-model access, or build 100% code-generated zero-API-cost games. [Model catalog](https://github.com/nexu-io/opengame/blob/main/gateway/catalog.ts) · [Provider setup](https://github.com/nexu-io/opengame/blob/main/docs/model-gateway.md)

### 3. Automated Game QA, Balance Simulation & Auto-Trailers

Agents shouldn't just output code and hope it runs. OpenGame enforces an automated engineering verification loop before marking any game **ready**:

1. **Static & 50-Tick Logic Validation (`openmotion_game_validate`)** — Verifies `index.html`, allowed asset/CDN policies, required deterministic exports, and runs a 50-tick smoke test (`< 5 ms` per tick).
2. **3-Tier Deterministic Balance Simulation (`openmotion_game_simulate`)** — Executes bounded headless routes without a browser to verify that a skilled `reference` route reaches a real win milestone, a degraded weak route struggles, and an `idle` player loses cleanly (`< 2500` ticks).
3. **Headless Chromium Playtesting (`openmotion_game_playtest`)** — Drives real keyboard/mouse/touch controls across 1–4 clients, checking 3C responsiveness, `390×844` mobile layout integrity, media URL loads, and zero console/network errors.
4. **Game-Only Cover Capture (`openmotion_game_capture_cover`)** — Captures a clean `1280×720` (or `720×1280` for portrait games) PNG directly from the game canvas in isolated headless Chrome.
5. **Automated Gameplay Trailer (`openmotion_game_trailer`)** — Records three real 5-second headless gameplay clips at `1280×720` (or `720×1280` for portrait games), composes an editable ~19-second title + highlights + Play Now trailer, and renders an MP4 ready for social launch.

<a id="publish-monetize"></a>

## 🚀 End-to-End Distribution & Monetization

Turn playable prototypes into real revenue — whether through **TapTap**, **CrazyGames**, **WeChat / Douyin / QQ Mini Games**, **Xiaohongshu**, **Telegram**, **itch.io**, or **9 mobile playable ad networks** for user acquisition. OpenGame is built to take solo creators from one prompt to their first **$100K game**.

| Stage | Available Today | Roadmap (In Progress) |
| --- | --- | --- |
| **Play & Local Catalog** | Publish straight to your local OpenGame Studio market (`opendesign_publish target="local_market"`) with play tracking, favorites, and 1-click Remix | **Top 100 Profitable Mini-Game Templates** curated by genre & revenue mechanics for instant remixing |
| **Instant Web Share** | One-click static bundle & live web share link via OpenDesign Cloud (`opendesign_publish target="cloud_web"`), rewriting local media URLs and compressing assets automatically | Custom domain & embeddable game widget cards |
| **Mobile Playable Ads (9 Networks)** | Built-in **9:16 Playable Ad mode** (`playableAd: true`) + **9 ad-network tiles** directly in the Publish panel (**MRAID**, **AppLovin**, **Google Ads**, **Unity**, **Meta**, **TikTok / Pangle**, **Mintegral**, **Moloco**, **Liftoff**): pick a network, enter the store link, export spec-compliant single-file HTML or Zip packages with the right store CTA & size checks, plus direct console links for all 8 named ad networks (and MRAID specs for generic MRAID consoles) | Multi-network batch export & automated creative A/B variants |
| **TapTap (Agent-Guided CLI)** | Click **TapTap** in the Publish panel to hand off to your Agent via the official **`@taptap/cli`** ([guide](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/taptap-h5-publish.md)): auto-installs CLI if missing → sends login link for user authorization → creates the game → builds & preflights the H5 zip (pauses to advise asset compression if export exceeds 64 MiB) → uploads & binds the main package → uploads 512×512 icon, 1920×1080 promo art & store metadata → shoots 3 native-orientation gameplay screenshots itself via one headless playtest (`1280×720` landscape or `720×1280` portrait) and offers to turn them into captioned store screenshots and 16:9 key art with the user's own Agent or OpenDesign image generation. Agreements, qualifications & final review submission stay with the user | Expanded review-readiness checks |
| **Game Platforms & Mini-Games (9 Targets)** | Unified Game Publish panel with **9 game platforms** — automated packaging & preflight for **WeChat Mini Games** (3-step wizard with QR preview & upload), **TapTap** (H5 zip + Agent-guided via official CLI), **CrazyGames** (Basic Launch & SDK v3 Full Launch packaging, preflight & Agent-guided Developer Portal automation; [guide](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/crazygames-publish.md)), **Xiaohongshu**, **Douyin Interactive Space**, and **itch.io**; guided DevTools/console flows for **Douyin Mini Games** and **QQ Mini Games**; and **Telegram** (publish the OpenDesign web link and attach it via BotFather) — alongside recorded MP4 gameplay trailers | Automated packaging & deeper Agent-guided publishing for Douyin Mini Games, QQ Mini Games, WeChat & additional global web portals (Poki) |
| **AI Game Playground** | Local single-player & existing room-based playtesting | **Multi-Model Live Game Arena** — pit multiple frontier LLMs against each other inside live games in real time |

<a id="technical-guide"></a>

## 🛠️ Setup & MCP Tools

<a id="agent-setup"></a> <a id="choose-agent"></a>

### Connect Your Local Agent

Choose your agent to connect the local OpenGame MCP server and Skills:

<p>

- <a id="deepseek-setup"></a>**DeepSeek TUI / Harness** · Install the `openmotion-game` skill and connect the local MCP tools via Cordis configuration, or run `node integrations/dsh/install.ts` from the checkout. [DeepSeek Harness guide](https://github.com/nexu-io/opengame/blob/main/docs/agent-adapters.md#deepseek-harness)
- <a id="claude-setup"></a>**Claude Code** · Add the stdio MCP entry below, install the `openmotion-game` skill, and run `/mcp` to verify the tools are active.
- <a id="codex-setup"></a>**Codex CLI** · Run `bash scripts/install-motion.command` from the checkout to register the local plugin and MCP server automatically.
- <a id="workbuddy-setup"></a>**WorkBuddy** · Import the connector or paste the `mcp.json` configuration below. [WorkBuddy guide](https://github.com/nexu-io/opengame/blob/main/docs/agent-adapters.md#workbuddy)

<a id="manual-mcp"></a>

#### Manual stdio MCP configuration (works in any MCP client)

```json
{
  "mcpServers": {
    "openmotion": {
      "command": "/absolute/path/to/node",
      "args": ["--experimental-strip-types", "/absolute/path/to/opengame/mcp.ts"],
      "env": {
        "MOTION_DATA_DIR": "/absolute/path/to/opengame-data"
      }
    }
  }
}
```

> Keep `MOTION_DATA_DIR` outside the git checkout so your games, generated assets, and provider keys stay cleanly separated from repository updates. Source checkouts default to the unified 15-tool **OpenDesign Kernel v2** (`opendesign_*`, matching `/mcp` and `openmotion setup`), while still accepting legacy `openmotion_*` calls server-side; set `"OPENDESIGN_MCP_KERNEL": "legacy"` in `env` only if an older client requires legacy tool names in `tools/list`. See the [full setup guide](https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md) and [architecture reference](https://github.com/nexu-io/opengame/blob/main/docs/opengame-architecture.md).

### 12 Dedicated Game MCP Tools

OpenGame exposes a complete game-engineering tool surface over local stdio MCP (using the shared `openmotion_game_*` namespace so existing hosts and adapters stay 100% compatible):

| MCP Tool | Purpose |
| --- | --- |
| `openmotion_game_create` | Create a new game draft (2D, 3D with vendored Three.js, or 9:16 `playableAd`) and return the complete agent brief |
| `openmotion_game_get` | Read a game card, lifecycle status, and full file inventory |
| `openmotion_game_read_file` | Read any source or design file inside a game project |
| `openmotion_game_write_files` | Batch-write cohesive game source and design files (up to 100 text files / 8 MiB per owned game) |
| `openmotion_game_update_meta` | Merge title, description, controls, cover path, and localized metadata (`zh-CN`, etc.) |
| `openmotion_game_validate` | Check `index.html`, CDN policy, deterministic logic exports, and run a 50-tick smoke test |
| `openmotion_game_simulate` | Run bounded 3-tier deterministic headless simulations (`reference` win / weak / `idle` loss) |
| `openmotion_game_playtest` | Launch isolated headless Chrome (1–4 clients) to test real input controls, `390×844` layout, and console cleanliness |
| `openmotion_game_capture_cover` | Capture a clean `1280×720` (or `720×1280` portrait) PNG directly from the game canvas into `assets/cover.png` |
| `openmotion_game_trailer` | Record real headless gameplay clips and render an editable ~19-second MP4 trailer |
| `openmotion_game_set_status` | Transition lifecycle status (`building`, `ready`, `failed`) |
| `openmotion_game_publish` | Revalidate and publish the game into the local Game Studio catalog |

Plus **`openmotion_media_use`** (discover & inspect configured BYOK multimodal models) and **`openmotion_assets_use`** (generate images/music/voice/video and run `action: "web_publish"` for one-click cloud share links). [Full MCP contract](https://github.com/nexu-io/opengame/blob/main/docs/mcp-phase1-tools.md)

### Game Engineering Skill & 18 Reference Handbooks

Every connected agent can read [`skills/openmotion-game/SKILL.md`](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/SKILL.md) (or `openmotion://workflow/game/start` via MCP resources) along with 18 specialized engineering handbooks:

| Domain | Reference Guides |
| --- | --- |
| **Game Design & Structure** | [Brief Standard](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-brief.md) · [Genres & Core Loops](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-genres.md) · [Design System](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-design-system.md) · [Reference Lookup](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-lookup.md) |
| **3C, Controls & Game Feel** | [3C Modules](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-3c-modules.md) · [Game Feel & Craft](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-feel-craft.md) · [Production Flow](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-flow.md) |
| **Visuals, 2D/3D & Audio** | [Stylization](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-stylization.md) · [Textures](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-textures.md) · [2D Animation](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-2d-animation.md) · [3D Animation](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-3d-animation.md) · [Procedural Motion](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-procedural-animation.md) · [Audio & Web Audio](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-audio.md) |
| **Playable Ads & Quality Gates** | [Playable Ad Spec](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-playable-ad.md) · [Quality Gates](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/game-gates.md) · [Review Rubric](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/references/review-rubric.md) |

### Tech Stack & Source Map

| Layer | Technology | Entry Points |
| --- | --- | --- |
| **OpenGame Studio UI** | React 19, TypeScript 5.9, Vite 6, Tailwind CSS 4, Zustand | [GameStudio.tsx](https://github.com/nexu-io/opengame/blob/main/studio/src/motion/game/GameStudio.tsx) · [gameCatalog.ts](https://github.com/nexu-io/opengame/blob/main/studio/src/motion/game/gameCatalog.ts) |
| **Game Runtime & QA** | Node.js, native HTTP, Puppeteer Core / Chrome, deterministic simulator | [game-projects.ts](https://github.com/nexu-io/opengame/blob/main/game-projects.ts) · [shared/game-contract.ts](https://github.com/nexu-io/opengame/blob/main/shared/game-contract.ts) · [server.ts](https://github.com/nexu-io/opengame/blob/main/server.ts) |
| **MCP & Agent Skills** | Local stdio MCP server, `opengame` entry Skill, `openmotion-game` workflow & 18 handbooks | [mcp.ts](https://github.com/nexu-io/opengame/blob/main/mcp.ts) · [skills/opengame/SKILL.md](https://github.com/nexu-io/opengame/blob/main/skills/opengame/SKILL.md) · [skills/openmotion-game/](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/) |
| **Multimodal Gateway** | BYOK model discovery, job polling, asset library & web publish | [gateway/service.ts](https://github.com/nexu-io/opengame/blob/main/gateway/service.ts) · [gateway/catalog.ts](https://github.com/nexu-io/opengame/blob/main/gateway/catalog.ts) · [docs/assets.md](https://github.com/nexu-io/opengame/blob/main/docs/assets.md) |
| **Playable Templates** | 25 standalone HTML5 / Canvas / Three.js games with covers & metadata | [templates/games/](https://github.com/nexu-io/opengame/blob/main/templates/games/) |
| **Trailer Pipeline** | Headless gameplay capture + HTML composition + FFmpeg MP4 export | [docs/usage.md](https://github.com/nexu-io/opengame/blob/main/docs/usage.md) · [scripts/verify-export.ts](https://github.com/nexu-io/opengame/blob/main/scripts/verify-export.ts) |

<a id="community"></a>

## 🤝 Build Games Together

Share a playable game template, a remixable mini-game genre kit, an art-style guide, a platform publishing script (WeChat / Douyin / TikTok / itch.io), or a Game Studio improvement.

| Contribution | What to include |
| --- | --- |
| **A playable game template** | Self-contained folder under `templates/games/<id>/` with `index.html`, `game.json`, `cover.webp`, and optional `DESIGN.md` |
| **A genre or playable-ad recipe** | Clear 3C rules, balance invariants, and reference verification notes |
| **Platform publishing adapters** | Packaging scripts, manifest generators, or submission checklists for mini-game & web portals |
| **Agent & model integrations** | Host setup adapters or BYOK multimodal provider support |

[Contribute](https://github.com/nexu-io/opengame/blob/main/CONTRIBUTING.md) · [Repository Guidelines](https://github.com/nexu-io/opengame/blob/main/AGENTS.md) · [Report an Issue](https://github.com/nexu-io/opengame/issues)

<a id="acknowledgements"></a>

## 🙏 Acknowledgements & Open-Source Attribution

OpenGame is built on and inspired by the open-source game, creative tooling, and AI agent community.

### Core Foundations & Major Inspirations

| Project | License | How OpenGame Builds On / References It |
| --- | --- | --- |
| **[Higgsfield AI Skills](https://github.com/higgsfield-ai/skills)** | MIT | Source of several ported and adapted game craft handbooks under [skills/openmotion-game/](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/) ([PROVENANCE.md](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/PROVENANCE.md) · [LICENSE-HIGGSFIELD](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/LICENSE-HIGGSFIELD)) |
| **[HeyGen Hyperframes](https://github.com/heygen-com/hyperframes)** | Apache-2.0 | Upstream Studio editor foundation ([studio/LICENSE](https://github.com/nexu-io/opengame/blob/main/studio/LICENSE)) and automated gameplay trailer composition & MP4 rendering engine |
| **[DSH Game Studio](https://github.com/ZSeven-W/dsh-game-studio)** & **[dsh-games](https://github.com/finiking/dsh-games)** (by [@FiniYang](https://x.com/FiniYang)) | Open Source | Early open-source inspiration and reference for DeepSeek Harness (DSH) AI-native game creation workflows, automated playtesting, and playable game walls |
| **[OpenDesign](https://github.com/nexu-io/open-design)** & **[OpenMotion](https://github.com/nexu-io/openmotion)** | Apache-2.0 | Shared open-source design system, multimodal Model Gateway, workspace architecture, and MCP tool contracts |
| **[Three.js](https://github.com/mrdoob/three.js)** | MIT | Vendored offline 3D rendering engine and model/skeleton loaders powering 3D templates and agent-built 3D games ([LICENSE-three.txt](https://github.com/nexu-io/opengame/blob/main/templates/game-kits/vendor/LICENSE-three.txt)) |
| **[OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A)** | Apache-2.0 | Source of the four adapted offline Three.js 3D runtime kits (`VfxKit.js`, `CollisionProbe.js`, `GameFeel.js`, `VisualKit.js`, pinned revision [`889fcac`](https://github.com/OpenDCAI/GameFactory-3A/commit/889fcac0dd974cf8eab64a507ece3d5c6ecba7ff)) bundled under [templates/game-kits/vendor/](https://github.com/nexu-io/opengame/blob/main/templates/game-kits/vendor/) ([NOTICE-GameFactory-3A.md](https://github.com/nexu-io/opengame/blob/main/templates/game-kits/vendor/NOTICE-GameFactory-3A.md) · [LICENSE-GameFactory-3A.txt](https://github.com/nexu-io/opengame/blob/main/templates/game-kits/vendor/LICENSE-GameFactory-3A.txt)) |
| **[KayKit Adventurers Character Pack](https://www.kaylousberg.com/)** (by Kay Lousberg) | CC0 | Bundled offline rigged 3D characters (Mage & Knight) under [templates/game-kits/characters/](https://github.com/nexu-io/opengame/blob/main/templates/game-kits/characters/) ([LICENSE-KayKit.txt](https://github.com/nexu-io/opengame/blob/main/templates/game-kits/characters/LICENSE-KayKit.txt)) |
| **[Cocos Creator / Cocos Engine](https://github.com/cocos/cocos-engine)** | MIT | Open-source game engine runtime powering offline-playable mini-game templates |
| **[Model Context Protocol (MCP) SDK](https://github.com/modelcontextprotocol/typescript-sdk)** & **[Vercel Skills CLI](https://github.com/vercel-labs/skills)** | MIT / Apache-2.0 | Standard protocol for connecting 22 local AI agents and lightweight Skill distribution |

We also thank the broader open-source ecosystem powering our stack: **Puppeteer & Chrome for Testing**, **FFmpeg**, **Dockview**, **CodeMirror 6**, **Lexical**, **React**, **Vite**, **Tailwind CSS**, **Zustand**, **Electron**, **GSAP**, **DiceBear** (Micah avatar style, CC BY 4.0, [attribution](https://github.com/nexu-io/opengame/blob/main/studio/skill-cover-attribution.md)), and open-source fonts (**Albert Sans**, **IBM Plex Mono**, **Instrument Serif**, SIL OFL 1.1).

### Community Game Showcase Credits

Special thanks to the creators whose publicly shared AI browser games are featured as inspiration links in Game Studio (click any tile to visit the creator's original post):

<p>

> **Notice:** Community games link directly to their creators' original pages and remain the sole property of their respective authors — no third-party source code is copied. If you are a creator and would like your work updated, credited differently, or removed, please [open an issue](https://github.com/nexu-io/opengame/issues) and we will address it promptly.

## Contributors

Thanks to everyone who has taken part — code, game templates, skills, docs, feedback, and issues.

<a href="https://github.com/nexu-io/opengame/graphs/contributors">

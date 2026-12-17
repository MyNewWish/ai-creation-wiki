# OpenTV / OpenDesign TV (nexu-io/opentv) — README

> Source: https://github.com/nexu-io/opentv (README.md at commit e29ccbc95516be0cac33b1106dcf33b308699acf, committed 2026-12-17)
> Collected: 2026-12-17
> Published: Unknown

> **Note:** Apache-2.0 licensed open-source README, snapshotted whole (image tags stripped). Repository facts from the clone: LICENSE is Apache License 2.0; `skills/` holds 18 skill folders plus `catalog.json` at collection; READMEs also in Chinese, Japanese and Korean. Star count not collected.

<p align="center"></p>

<p align="center"><strong>🎬 Open-Source Alternative to Higgsfield &amp; LibTV — 💸 Cut AI Video Cost 10×, 🚀 Ship 1M-View Viral Hits &amp; $100K Dramas</strong></p>

<p align="center">
  
</p>

<p align="center">
  <a href="package.json"></a>
  <a href="LICENSE"></a>
  <a href="https://github.com/nexu-io/open-design"></a>
</p>

<p align="center">
  <a href="https://go.open-design.ai/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=opentv&amp;utm_content=readme_en"></a>
  <a href="https://discord.com/invite/M7NnHS9gNa"></a>
  <a href="https://x.com/OpenDesignHQ"></a>
  <a href="https://x.com/OpenDesignDevs"></a>
  <a href="https://www.youtube.com/channel/UChtshixMhvtgBWzoD9R_Qfg"></a>
</p>

<p align="center"><a href="#workspace">Workspace</a> · <a href="#quick-start">Quick Start</a> · <a href="#agent-wall">Agents</a> · <a href="#showcase">Showcase</a> · <a href="#features">Why OpenTV</a> · <a href="#publish-monetize">Platforms &amp; Roadmap</a> · <a href="#technical-guide">Setup &amp; MCP</a> · <a href="#community">Community</a></p>

<div align="center">

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

</div>

# 📺 Introducing OpenTV

✨ OpenTV is the **open-source, local-first alternative to Higgsfield & LibTV** — and the **best open-source tool to both make and watch hit short dramas & motion comics** for **ReelShort, DramaBox, PineDrama, and Hongguo** at **💸 1/10 the production cost**.

- 🤖 **Native BYOA — Direct Full Short Dramas with Your Coding Agent.** Drive script breakdown, infinite-canvas DAGs, keyframes, video, lip-sync, and FFmpeg mastering straight from **GPT-6.3 Astra** (frame reading / 3D / subtitles), **Codex**, **Claude Code**, **DeepSeek (DSH)**, **Antigravity**, or **WorkBuddy** over **49 Headless MCP tools**.
- 🎬 **210+ One-Click Remixable Short Drama Workflows.** Start from 210+ built-in short drama, motion comic, lip-sync ad, and A/B templates — swap cast, art style, voices, and languages in minutes.
- 🌍 **Make One Short Drama, Monetize Globally:** 🎨 Create → 🗣️ Localize → 💰 Distribute. Produce at 1/10 cost with **MiniMax H3**, **HappyWan**, **MAGI-2**, and **Nano Banana 3**, then spin one master storyboard into EN/JA/KO/ES dubs, lip-sync & SRT — monetizing simultaneously across **ReelShort, DramaBox, PineDrama, BUMP, Vigloo, Hongguo, TikTok & Instagram Reels**.
- 💻 **Local-First & Uncapped Concurrency.** Plain local folders + native Electron desktop app. Run **100% login-free with BYOK** (`631+` models), or sign in with **[OpenDesign Go](https://go.open-design.ai/?utm_source=github&utm_medium=referral&utm_campaign=opentv&utm_content=readme_en)** for unified access to frontier LLMs and multimodal models.

<a id="workspace"></a>

## 🎛️ Inside OpenTV

<details open>
<summary><strong>Product screenshots (7)</strong></summary>

<table width="100%">
<tr>
<td colspan="2">
<a href="docs/assets/readme/workspace.webp"></a><br>
<strong>Canvas</strong> (from Zeno’s <a href="https://r.open-design.ai/files/c6ab9fc7c809b45498e7f72e23019728a1b30a0a5c95ca02a6be87ecad701044">UnTouchable</a> music video template)
</td>
</tr>
<tr>
<td colspan="2">
<a href="docs/assets/readme/studio/director-3d.webp"></a><br>
<strong>3D Director Desk</strong>
</td>
</tr>
<tr>
<td colspan="2">
<a href="docs/assets/readme/studio/editor.webp"></a><br>
<strong>Video editor</strong>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/assets/readme/studio/home.webp"></a><br>
<strong>Home</strong>
</td>
<td width="50%" valign="top">
<a href="docs/assets/readme/studio/adapt.webp"></a><br>
<strong>Drama adaptation</strong>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="docs/assets/readme/studio/media.webp"></a><br>
<strong>Project media</strong>
</td>
<td width="50%" valign="top">
<a href="docs/assets/readme/studio/export.webp"></a><br>
<strong>Export and share</strong>
</td>
</tr>
</table>

</details>

<a id="quick-start"></a>

## ⚡ Quick Start

### 1. Launch Native Desktop App (macOS, Windows & Linux)

Includes a bundled local engine, native folder picker, and automatic local CLI agent discovery.

**Download the latest stable release**

[macOS (Apple silicon)](https://releases.open-design.ai/opentv/desktop/stable/latest/OpenDesign-TV-mac-arm64.dmg) · [macOS (Intel)](https://releases.open-design.ai/opentv/desktop/stable/latest/OpenDesign-TV-mac-x64.dmg) · [Windows (x64)](https://releases.open-design.ai/opentv/desktop/stable/latest/OpenDesign-TV-win-x64-setup.exe)

[All versions, release notes, and backup downloads](https://github.com/nexu-io/opentv/releases)

To run from source, install **Node.js `>= 22.19.0`** and **FFmpeg / FFprobe** (`brew install ffmpeg` on macOS).

```sh
git clone https://github.com/nexu-io/opentv.git
cd opentv && npm install && npm run build
cd desktop && npm install && npm run dev
```

### 2. Connect 22 Local Coding Agents in One Command (BYOA)

Configures your host, installs built-in Skills, and verifies the MCP handshake (see [`install.md`](install.md) or `/mcp-hub` inside Studio):

```sh
npm run setup -- --host codex   # also: claude | agy | cursor | opencode | workbuddy | deepseek
npm run mcp:check
```

Then prompt your agent directly:

```text
Use OpenTV MCP tools and opentv://skills/short-drama to create a 9:16 cyberpunk mystery short drama with locked character & style consistency, render shots with MiniMax H3 and HappyWan, voice with Gemini TTS, and stitch final.mp4 with embedded SRT subtitles via FFmpeg.
```

### 3. Built-in Production Skills

Located in [`skills/`](skills/) and exposed as 5 MCP Resources (plus live canvas state `opentv://project/current/canvas`):
- **`opentv-director`** (`opentv://skills/director`): Infinite-canvas DAGs, entity locks, and multi-take control.
- **`opentv-short-drama`** (`opentv://skills/short-drama`): `9:16` vertical hook pacing and 1/10-cost model routing.
- **`opentv-drama-adaptation`** (`opentv://skills/drama-adaptation`) — Follow the scene breakdown, screenwriting and directing steps for a short drama.
- **`opentv-comic-drama`** (`opentv://skills/comic-drama`): Novel-to-storyboard panels, character sheets, and animated synthesis.
- **`opentv-3d-sculta`** (`opentv://skills/sculta-3d`): Zero-GPU pure-Rust **Sculta** 3D white-box blocking wired into keyframes & video.

### 4. Run Web Studio from Source (Browser Mode)

```sh
git clone https://github.com/nexu-io/opentv.git
cd opentv && npm install
cp .env.example .env.local   # add ATLASCLOUD_API_KEY (or sign in to OpenDesign Go in Settings)
npm run build && npm start   # open http://127.0.0.1:41730 (`npm run dev` for hot reload)
```

<a id="agent-wall"></a>

**Works with 22 Local Agents (BYOA)** · [Choose your agent](#choose-agent)

<p align="center"><a href="#choose-agent"><picture></picture></a></p>

<a id="showcase"></a>

## 🎬 210+ Remixable Video Templates & Real Rendered Cases

OpenTV ships **210+ ready-to-remix video templates** (short dramas, motion comics, AI films, music MVs, commercial TVCs, and pet IPs), end-to-end rendered films ([`examples/`](examples/)), 5 zero-GPU **Sculta** 3D sets ([`examples/sets/`](examples/sets/)), and 16 built-in Director Skills ([`skills/`](skills/)).

### Featured Picks from 210+ Video Templates

<table width="100%">
<tr>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/8c3542a75a1783dec0f368061b8afbf7f570b29fc28795216dbf9f47507a5f46"></a><br>
<strong>The Peephole (猫眼)</strong> · <code>Short Drama · Twist Thriller</code> · by Ziv生成中<br>
<a href="https://r.open-design.ai/files/8c3542a75a1783dec0f368061b8afbf7f570b29fc28795216dbf9f47507a5f46">Watch video preview →</a>
</td>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/6707f1b92f2212ee50d7e47e56025072c03883b6cb89d6c222130f4d04c93d67"></a><br>
<strong>GRID (格子)</strong> · <code>AI Short Film · 01:58</code> · by 星星<br>
<a href="https://r.open-design.ai/files/6707f1b92f2212ee50d7e47e56025072c03883b6cb89d6c222130f4d04c93d67">Watch video preview →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/81f69cc3cd52a7f627b2e61988265c7f66c456f5d117faa7c0cf235bafa3472d"></a><br>
<strong>Bone Swap (换骨)</strong> · <code>Eastern Folklore · 03:31</code> · by 都都沉Doc<br>
<a href="https://r.open-design.ai/files/81f69cc3cd52a7f627b2e61988265c7f66c456f5d117faa7c0cf235bafa3472d">Watch video preview →</a>
</td>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/c6ab9fc7c809b45498e7f72e23019728a1b30a0a5c95ca02a6be87ecad701044"></a><br>
<strong>UnTouchable</strong> · <code>AI Music MV · 02:38</code> · by Zeno<br>
<a href="https://r.open-design.ai/files/c6ab9fc7c809b45498e7f72e23019728a1b30a0a5c95ca02a6be87ecad701044">Watch video preview →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/c922fd7c55ac96a2f454de2f7d36cd79f914e8b731f9aaf6145e6ea5bcaa78f4"></a><br>
<strong>GAEA Ep.4 · Ascending Dragon</strong> · <code>Epic Fantasy · 04:01</code> · by Zorq<br>
<a href="https://r.open-design.ai/files/c922fd7c55ac96a2f454de2f7d36cd79f914e8b731f9aaf6145e6ea5bcaa78f4">Watch video preview →</a>
</td>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/e8042a0e8c948f90876cbfc0db3b30b9bcede81285fa2fe210a021d780d7b3f5"></a><br>
<strong>The Regent’s Scheme (薄情郡主)</strong> · <code>Period Romance · 00:59</code> · by 短剧精选<br>
<a href="https://r.open-design.ai/files/e8042a0e8c948f90876cbfc0db3b30b9bcede81285fa2fe210a021d780d7b3f5">Watch video preview →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/9dc8de9aab31ef5d5c06130d8016210b381207d1a964f64a804c75e91b5e3409"></a><br>
<strong>Action Camera TVC</strong> · <code>Commercial Ad · 00:41</code> · by 小杰AIGC<br>
<a href="https://r.open-design.ai/files/9dc8de9aab31ef5d5c06130d8016210b381207d1a964f64a804c75e91b5e3409">Watch video preview →</a>
</td>
<td width="50%" valign="top">
<a href="https://r.open-design.ai/files/739583ba8cbfc2c32908bfdbe115b7eb9d9f04df9c1417d9c311e4da62c690f3"></a><br>
<strong>Doudou’s Cat Family (橘猫豆豆的一家)</strong> · <code>Pet IP Series</code> · by 大壮二壮动漫馆<br>
<a href="https://r.open-design.ai/files/739583ba8cbfc2c32908bfdbe115b7eb9d9f04df9c1417d9c311e4da62c690f3">Watch video preview →</a>
</td>
</tr>
</table>

<a id="features"></a>

## ✨ Why OpenTV

### 1. Compared to Closed SaaS Studios (LibTV / Higgsfield / OpenArt)

| Dimension | Closed SaaS Studios | OpenTV |
| --- | --- | --- |
| **Agent Architecture** | Closed built-in assistant | **Native BYOA + 49 Headless MCP Tools** (GPT-6.3 Astra / Codex / Claude Code / DeepSeek DSH) |
| **Concurrency** | Single-job cloud queues (`HTTP 429`) | **Uncapped local scheduling** + multi-provider BYOK + SHA-256 optimistic locks |
| **Models & Cost** | Proprietary credits (`~$15–$50+`/ep) | **Open BYOK** (631+ models) + **OpenDesign Go** at-cost (**`~$1.50–$3.50`/ep**) |
| **One-Plan Sync** | Separate agent & video bills | **Desktop `cc-switch` sync**: one plan for coding agents & multimodal video |
| **Canvas & LLM Nodes** | Fixed web flows | **Single-node polish + Agent DAG** + advanced LLM/VLM nodes (breakdown, frame reading, subtitles) |
| **Ownership & License** | Cloud-hosted, closed | **Plain local folders** + `.opentv.zip` + **FFmpeg** + **Apache-2.0 Open Source** |

**Try these prompts in your agent:**

```text
# 1. 9:16 vertical mystery short drama (locked cast + SRT)
Use opentv_create_project and opentv_extract_entities for a 9:16 cyberpunk detective drama. Lock character/style, generate keyframes with nano-banana-3, render 5s shots with minimax/h3-developer and happywan, voice with gemini-2.5-flash-tts, and stitch final.mp4 with SRT.
```

```text
# 2. Novel chapter to 16:9 motion comic
Read assets/scripts/, cast distinct character voices, generate panels with gpt-image-2.5-flare and nano-banana-3, animate with magi-2, and export a 16:9 master.
```

<a id="model-wall"></a> <a id="cost-models"></a>

### 2. Full-Stack 1/10-Cost Multimodal Model Wall (BYOK + OpenDesign Go)

<p>
  &nbsp;&nbsp;
  &nbsp;&nbsp;
  &nbsp;&nbsp;
  
</p>
<p>
  &nbsp;&nbsp;
  &nbsp;&nbsp;
  &nbsp;&nbsp;
  
</p>
<p>
  &nbsp;&nbsp;
  &nbsp;&nbsp;
  &nbsp;&nbsp;
  
</p>

| Layer | 1/10-Cost Workhorses | Flagship & Specialist Options |
| --- | --- | --- |
| **Script, Director & Vision** | `DeepSeek V4.1 Flash` (`$0.14/1M`), `MiMo V2.6` | `GPT-6.3 Astra` (frame reading / 3D / subtitles), `Claude`, `Gemini` |
| **Keyframes & Panels** | `GPT Image 2.5 Flare` (`$0.003/img`), `Nano Banana 3` (`$0.017/img`) | `GPT Image 2.6`, `Seedream 5.5`, `FLUX`, `Image Upscaler` |
| **Shot Video & Acting** | `MiniMax H3 Dev` (`$0.015/s`), `HappyWan` (`$0.045/s`) | `MAGI-2` (`$0.08/s`), `Kling 4.5`, `Seedance 2.5`, `Veo` |
| **Lip-Sync, Extend & Upscale** | `VEED Lip-Sync` (`$0.013`), `Video Upscaler` (`$0.018`) | `Sync Lip-Sync v3`, `H3 Ref2V`, `HappyWan Extend` |
| **Audio & Mastering** | `Gemini 2.5 Flash TTS` (`$0.004`), Local **FFmpeg** (`$0`) | `ElevenLabs v3`, `BytePlus Speech`, `Suno`, 3D Previz (Roadmap) |

#### 10× Cost Reduction Breakdown

| Stack / Platform | Representative Models | Rate | 60s Episode |
| --- | --- | --- | --- |
| **Global Cloud Flagships** (ref) | Artlist / Runway | `~$0.37 – $0.50/s` | `$25 – $50+` |
| **Closed Canvas Studios** (ref) | Higgsfield / OpenArt / LibTV | `~$0.12 – $0.265/s` | `$15 – $25+` |
| **Flagship API Baseline** | `bytedance/seedance-2.5` | `$0.125/s` | `~$8.50` |
| **OpenTV Standard Mix** | `happywan` · `magi-2` | **`$0.045 – $0.080/s`** | **`~$3.00 – $5.10`** |
| **OpenTV 1/10-Cost Mix** | `minimax/h3-developer` · `nano-banana-3` | **`$0.015/s` · `$0.017/img`** | **`~$1.50 – $3.50`** |
| **OpenTV Local H3** (Roadmap) | One-click desktop local MiniMax H3 | **`$0/s`** | **`$0` inference** |

<details>
<summary><strong>Expand 52 curated models &amp; aliases (<code>shared/model-presets.ts</code>)</strong></summary>

| Modality | Model ID | Rate | Best For |
| --- | --- | --- | --- |
| **Video** | `minimax/h3-developer/image-to-video` | **`$0.015/s`** | High-volume shot rendering (8.3× cheaper than Seedance 2.5) |
| **Video** | `minimax/h3-max-turbo/image-to-video` | **`$0.024/s`** | Fast, crisp image-to-video |
| **Video** | `alibaba/happywan/image-to-video` · `video-extend` | **`$0.045/s`** | Expressive acting, `Ref2V`, first/last frame & extend |
| **Video** | `sand-ai/magi-2/image-to-video` | **`$0.080/s`** | Long-horizon physics & action continuity |
| **Video** | `kwaivgi/kling-v3.0-pro/image-to-video` | **`$0.095/s`** | Cinematic camera choreography |
| **Video** | `veed/lipsync` · `atlascloud/video-upscaler` | **`$0.013` / `$0.018`** | Lip-sync & HD/4K video upscaling |
| **Image** | `openai/gpt-image-2.5-flare/text-to-image` | **`$0.003/img`** | Ultra-cheap storyboard drafts & comic panels |
| **Image** | `google/nano-banana-3/text-to-image` · `edit` | **`$0.017/img`** | Consistent character lookdev & multi-ref edits |
| **Text / Audio** | `deepseek-v4.1-flash` · `gemini-2.5-flash-tts` | **`$0.14/1M` · `$0.004`** | Script breakdown, casting & multi-voice TTS |

</details>

> OpenTV charges zero software subscription fees. Add your own keys under **Settings → Providers** (AtlasCloud, Fal, WaveSpeed, OpenRouter, OpenAI-compatible) or sign in to **[OpenDesign Go](https://go.open-design.ai/?utm_source=github&utm_medium=referral&utm_campaign=opentv&utm_content=readme_en)**.

### 3. Automated Production Loop

1. **Script Breakdown & Casting**: Extract characters, locations, props, and assign voices.
2. **Consistency Locks**: Inject locked visual traits and reference frames into every downstream image and `Ref2V` shot.
3. **A/B Branches & Multi-Take History**: Compare parallel models per shot, switch takes, or cancel active jobs cleanly.
4. **Storyboard & Multi-Track Timeline**: Review shots sequentially, edit lines/voices inline, and align TTS + BGM/SFX.
5. **Deterministic Local FFmpeg Mastering**: Normalize `9:16` / `16:9` `1080p`, mix audio, and mux SRT.

<a id="publish-monetize"></a> <a id="roadmap"></a>

## 🚀 Make One Drama, Monetize Globally

Build the script and storyboard once — use OpenTV to spin out localized multi-language dubs, lip-sync, and subtitles to launch across top-grossing drama apps and ad networks simultaneously for your first **$100K hit series**:

### Global Monetization Platforms

| Region | Top Platforms | Monetization & Global Distribution |
| --- | --- | --- |
| **🇺🇸 United States (#1 IAP Market)** | **ReelShort**, **DramaBox**, **PineDrama** | **#1 Global IAP Revenue Market**: one-click English dubs & SRT for high-LTV viewers |
| **🇬🇧🇨🇦🇦🇺🇪🇺 UK, CA, AU & Europe** | **ReelShort**, **DramaBox**, **FlickReels** | **Multi-Language Arbitrage**: reuse one DAG for EN/FR/DE/ES dubbing & lip-sync with zero reshoot cost |
| **🇨🇳 Mainland China** | **Hongguo (红果短剧)**, **Douyin**, **Kuaishou**, **Xiaohongshu**, **Bilibili** | **Ad-Revenue Split & Paid Episodes**: 9:16 viral dramas & serialized motion comics |
| **🇯🇵🇰🇷 Japan & South Korea** | **NetShort**, **DramaBox**, **DramaWave**, **BUMP**, **Million**, **Vigloo** | **High-ARPU Subscription Markets**: localized anime/comic dramas & vertical thrillers |
| **🇮🇩🇮🇳 Southeast Asia & India** | **Melolo**, **PineDrama**, **FreeReels**, **Story TV**, **QuickTV**, **Kuku TV** | **High-Growth Scale**: 1/10-cost batch localization for rapid emerging-market reach |
| **🌍 Global Social & Ads** | **Instagram Reels**, **TikTok**, **YouTube Shorts**, **Meta / AppLovin** | **Performance Ad & UA Revenue**: 3s-hook UGC ads + **OpenTV × OpenGame** playable ad loops |

### Shipped Today vs. Roadmap

| Area | Shipped Today | Roadmap (In Progress) |
| --- | --- | --- |
| **100+ Viral Templates** | 4 built-in templates + Save Any Canvas + `.opentv.zip` | **TOP 100 Short-Drama, Multi-Episode Comic & Ad Templates** (ReelShort / DramaBox / Hongguo) |
| **One-Plan Agent Sync** | OpenDesign Go login + `npm run setup` + 49 MCP tools | **Desktop `cc-switch` LLM Sync** into Codex / Claude / Antigravity / Hermes / OpenCode + **DSH / WorkBuddy / ChatGPT** |
| **VLM & 3D Blockout Previz** | Dedicated `text`, `script`, and `director` LLM nodes | **GPT-6.3 Astra frame reading & auto-subtitling** + **Computer Use Blender / pure-Rust 3D (`Sculta`)** blockout rendering for another 10× cost drop |
| **Local `$0/s` GPU Runtime** | Dual-mode gateway (OpenDesign Go + BYOK) + Electron app | **One-click desktop local MiniMax H3 / ComfyUI** for unlimited `$0/s` local generation |
| **Plugins & Skill Marketplace** | 3 built-in Skills + MCP Resources | **Feishu / Notion / Web-Novel Plugins** (pull scripts straight to canvas) + **Skill Marketplace** |
| **UA Loop & Video Arena** | Lip-sync ad template + same-shot A/B branching | **OpenTV × [OpenGame](https://github.com/nexu-io/opengame)** acquisition dramas + playable ads & **Live Video Arena** |

<a id="technical-guide"></a>

## 🛠️ Headless Setup & 49 MCP Tools

<a id="agent-setup"></a> <a id="choose-agent"></a>

### Connect Your Local Agent (Zero QR · Dedicated `/mcp-hub`)

Exposes full headless control via managed Stdio (`~/.opentv/run-mcp.mjs`) or Streamable HTTP (`http://127.0.0.1:41730/mcp`): zero OAuth QR, direct local asset import, uncapped local execution, SHA-256 optimistic locking, and 1200s render timeouts. Run `npm run setup -- --host <agent>` or open `/mcp-hub`:

<p>
  <a href="#codex-setup"></a>&nbsp;&nbsp;
  <a href="#claude-setup"></a>&nbsp;&nbsp;
  <a href="#antigravity-setup"></a>&nbsp;&nbsp;
  <a href="#deepseek-setup"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>
</p>
<p>
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>
</p>
<p>
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>
</p>
<p>
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>
</p>
<p>
  <a href="#manual-mcp"></a>&nbsp;&nbsp;
  <a href="#manual-mcp"></a>
</p>

- <a id="codex-setup"></a>**Codex CLI**: `npm run setup -- --host codex` (or `http://127.0.0.1:41730/mcp` + `tool_timeout_sec = 1200`)
- <a id="claude-setup"></a>**Claude Code**: `npm run setup -- --host claude`, then `/mcp`
- <a id="antigravity-setup"></a>**Antigravity**: `npm run setup -- --host agy`
- <a id="deepseek-setup"></a>**DeepSeek (DSH) / WorkBuddy / ChatGPT**: `npm run setup -- --host deepseek|workbuddy|chatgpt` or copy from `/mcp-hub`

<a id="manual-mcp"></a>

```json
{
  "mcpServers": {
    "opentv": {
      "command": "node",
      "args": ["--experimental-strip-types", "/absolute/path/to/opentv/mcp/index.ts"]
    }
  }
}
```

### 49 Headless MCP Tools

- **Workflow API change.** For `opentv_run_workflow` and `POST /api/projects/:id/canvases/:cid/run`, send either non-empty, unique `nodeIds` or explicit `all: true`. Missing, ambiguous or empty scopes are rejected. If an Agent run has an unknown outcome, check the job and provider before manually regenerating in Studio.
- In Studio, select nodes to identify the subject. Choose the execution scope and media source explicitly to constrain the turn. For a partial result in a Studio session, use the tool named by `readMore.tool` with the returned call ID and offset. Standalone MCP clients can pin a media source with `requiredProviderId` on run calls.

| Group | Tools | Purpose |
| --- | --- | --- |
| **Account (2)** | `opentv_account_login`, `opentv_account_status` | Browser sign-in to OpenDesign & API key status |
| **Adaptation (6)** | `opentv_analyze_reference`, `opentv_adapt_analyze`, `opentv_adapt_list_sources`, `opentv_adapt_get_source`, `opentv_adapt_draft_script`, `opentv_adapt_build_workflow` | Analyze a reference, retrieve sources, draft a script and build an editable workflow |
| **Interactive Film-Game (8)** | `opentv_interactive_list`, `opentv_interactive_get`, `opentv_interactive_create`, `opentv_interactive_import_canvas`, `opentv_interactive_save`, `opentv_interactive_validate`, `opentv_interactive_simulate`, `opentv_interactive_export` | Author, validate, simulate and export interactive film-game stories |
| **Projects & Doctor (7)** | `opentv_doctor`, `opentv_list_projects`, `opentv_create_project`, `opentv_open_project`, `opentv_open_preview`, `opentv_list_canvases`, `opentv_create_canvas` | FFmpeg/provider diagnostics, projects, previews & canvas tabs |
| **Canvas Graph (8)** | `opentv_get_canvas`, `opentv_get_node`, `opentv_add_node`, `opentv_update_node`, `opentv_delete_node`, `opentv_connect_nodes`, `opentv_disconnect_nodes`, `opentv_batch_build_workflow` | Node CRUD, take switching, atomic DAG batch build & locks |
| **Assets & QA (4)** | `opentv_list_assets`, `opentv_import_asset`, `opentv_extract_entities`, `opentv_inspect_media` | Direct file import, entity/voice extraction & FFprobe QA |
| **Execution & Models (6)** | `opentv_run_node`, `opentv_run_workflow`, `opentv_get_job`, `opentv_list_jobs`, `opentv_cancel_job`, `opentv_list_models` | Single-shot/DAG execution, async jobs & 631+ models |
| **3D Blocking & Local H3 (4)** | `opentv_build_3d_sculta`, `opentv_render_3d_views`, `opentv_stage_update`, `opentv_local_h3_status` | Rust Sculta `.glb` sets, multi-angle views, `stage3d` cameras & local H3 GPU check |
| **Mastering & Templates (4)** | `opentv_stitch_video`, `opentv_export_project`, `opentv_list_templates`, `opentv_instantiate_template` | FFmpeg stitching + SRT mux, `.opentv.zip` & templates |

### Tech Stack & Source Map

| Layer | Core Stack | Entry Points |
| --- | --- | --- |
| **Studio UI** | React 19, TypeScript 5.9, Vite 6, `@xyflow/react`, Zustand | [`web/src/App.tsx`](web/src/App.tsx) · [`CanvasWorkspace.tsx`](web/src/components/canvas/CanvasWorkspace.tsx) |
| **Backend & FFmpeg** | Node.js 22.19+, Hono 5, SSE, FFmpeg / FFprobe | [`server/index.ts`](server/index.ts) · [`server/media/ffmpeg.ts`](server/media/ffmpeg.ts) |
| **Model Gateway** | OpenDesign Go (`vela`) + AtlasCloud / Fal / WaveSpeed | [`server/providers/`](server/providers/) · [`shared/model-presets.ts`](shared/model-presets.ts) |
| **MCP & Desktop** | `@modelcontextprotocol/sdk` + Electron Sidecar | [`mcp/index.ts`](mcp/index.ts) · [`desktop/src/main.ts`](desktop/src/main.ts) |

<a id="community"></a>

## 🤝 Build OpenTV Together

Contributions welcome across drama/ad templates ([`server/projects/templates.ts`](server/projects/templates.ts)), craft Skills ([`skills/`](skills/)), local GPU / BYOK adapters ([`server/providers/`](server/providers/)), and Feishu / Notion / 3D bridge plugins.

[Open an Issue](https://github.com/nexu-io/opentv/issues) · [Discord](https://discord.com/invite/M7NnHS9gNa) · [@OpenDesignHQ](https://x.com/OpenDesignHQ) · [@OpenDesignDevs](https://x.com/OpenDesignDevs)

**OpenDesign Open-Source Family:** [OpenDesign](https://github.com/nexu-io/open-design) · [OpenMotion](https://github.com/nexu-io/openmotion) · [OpenGame](https://github.com/nexu-io/opengame) · **OpenTV**

<a id="acknowledgements"></a>

## 🙏 Acknowledgements

| Project | License | Role |
| --- | --- | --- |
| **[OpenDesign](https://github.com/nexu-io/open-design)** &amp; **[OpenGame](https://github.com/nexu-io/opengame)** | Apache-2.0 | Shared model gateway, Electron sidecar, BYOA & MCP foundation |
| **[React Flow (`@xyflow/react`)](https://github.com/xyflow/xyflow)** · **[MCP SDK](https://github.com/modelcontextprotocol/typescript-sdk)** · **[FFmpeg](https://ffmpeg.org/)** | MIT / LGPL | Infinite canvas graph, 22-agent MCP protocol & local mastering |
| **[Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app)** · **[WaooWaoo](https://github.com/waooAI/waoowaoo)** · **[BeefTV](https://github.com/glanderness/BeefTV)** · **[Nomi](https://github.com/aqm857886159/Nomi)** · **[open-ai-canvas](https://github.com/ddcat-ai/open-ai-canvas)** · **[infinite-canvas](https://github.com/basketikun/infinite-canvas)** · **[video-canvas](https://github.com/zaylora/video-canvas)** | Community Ref | Inspiration across drama/comic pipelines, canvas & storyboard UX ([`docs/REFERENCES.md`](docs/REFERENCES.md)) |
| **Community Template Creators** | Original Authors | Attribution for original creators, studios, and channels featured in the template catalog, plus correction/removal requests ([`docs/TEMPLATE_CREDITS.md`](docs/TEMPLATE_CREDITS.md)) |

## Contributors

<a href="https://github.com/nexu-io/opentv/graphs/contributors">
  
</a>

## Star History

<a href="https://www.star-history.com/#nexu-io/opentv&amp;Date">
  <picture>
    
    
    
  </picture>
</a>

## License

[Apache-2.0](LICENSE) · [NOTICE](NOTICE)

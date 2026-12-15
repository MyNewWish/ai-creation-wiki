# Nomi (aqm857886159/Nomi README)

> Source: https://github.com/aqm857886159/Nomi
> Collected: 2026-12-10
> Published: Unknown

## Repository metadata (GitHub API, as of collection)

- Repository: aqm857886159/Nomi
- Description: Open-source AI video workbench. Bring any model or your local ComfyUI, and let Claude Code / Codex / Cursor direct it over MCP — storyboard, references, generation, editable first cut on a real timeline. Local-first: projects, prompts, and keys stay on your machine. No account, no telemetry.
- Homepage: https://nomiaqm.com
- Primary language: TypeScript
- GitHub license detection: AGPL-3.0
- Default branch: main
- Stars: 688
- Created: 2026-05-04
- Last push: 2026-12-10
- Topics: ai-agent, ai-filmmaking, ai-video, ai-video-generator, bring-your-own-key, claude-code, comfyui, creative-tools, desktop-app, image-generation, local-first, mcp, offline, seedance, storyboard, text-to-image, text-to-video, timeline-editor, video-editing, video-generation

## README

<a href="https://nomiaqm.com/en/">

<h1 align="center">Nomi — open-source, local-first AI video studio</h1>

  Tell its agent what you want to make. It plans the shots, generates keyframes and video, and lays them on your timeline —<br />
  with the models <em>you</em> connect, at the price <em>your provider</em> charges.

  <a href="#download"><b>Download</b></a> ·
  <a href="https://nomiaqm.com/en/">Website</a> ·
  <a href="https://atomgit.com/aqm857886159/Nomi">AtomGit mirror</a> ·
  <a href="#watch-the-film">Watch the 90-second film</a> ·
  <a href="https://nomiaqm.com/en/quickstart">Quick start</a> ·
  <a href="docs/integrate-with-your-agent-en.md">Let your AI connect it</a> ·
  <a href="#community">Community</a>
  <br />
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt-BR.md">Português</a> ·
  <a href="README.tr.md">Türkçe</a>

## At a glance

- **What it is:** a desktop AI video studio. Its agent splits your story into shots, generates keyframes and video, and lays them on a real timeline you can edit and export as MP4.
- **Platforms:** macOS (Apple Silicon and Intel) and Windows.
- **Price:** Nomi itself is free. You connect your own models and pay the provider directly at their price; no Nomi account, subscription or markup.
- **Models:** Seedance, Kling, Wan, Hailuo, Nano Banana, GPT Image and more, through APIMart, Kie.ai, Volcengine, ModelScope, a Dreamina membership, any OpenAI-compatible endpoint, or your local ComfyUI.
- **Agents:** a built-in MCP server lets Claude Code, Codex or Cursor drive Nomi.
- **Local-first:** projects, prompts and keys stay on your machine.
- **License:** AGPL-3.0-only since 2026-08-01. Releases up to v0.18.1 were published under Apache-2.0 and keep that license.
- **Latest version:** see [Releases](https://github.com/aqm857886159/Nomi/releases/latest).
- **Name:** this Nomi is an AI video app. It is unrelated to the Nomi AI companion chatbot at nomi.ai.

## Sponsors

Sponsors help keep Nomi free and open source. Sponsorship never buys default placement or a forced route: you connect only what you choose, with your own key, and pay them directly at their price. [Want to appear here?](#community)

<table>
<tr>
<td width="128" align="center"><a href="https://www.runninghub.ai/call-api?source=github"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/sponsors/runninghub-logo-dark.png" /><img src="docs/media/sponsors/runninghub-logo-light.png" alt="RunningHub API" width="96" /></picture></a></td>
<td><b><a href="https://www.runninghub.ai/call-api?source=github">RunningHub API</a></b> — access 400+ leading AI models (8,000+ versions, including Seedance, Kling, MiniMax, Nano Banana, Veo, and more) through one API, with high concurrency, pay-as-you-go elastic billing, end-to-end encryption, and free API testing. Nomi already includes RunningHub as an optional provider — paste your own Enterprise-Shared API key to use it. <b><a href="https://www.runninghub.ai/call-api?source=github">Test the API for Free →</a></b> (discounts &amp; free testing: <a href="mailto:zhenyuedong@haima.me">zhenyuedong@haima.me</a>). Thanks to RunningHub for sponsoring Nomi!</td>
</tr>
<tr>
<td width="128" align="center"><a href="https://gway.dev/sign-up?aff=8j8f"><img src="docs/media/sponsors/gway-logo.png" alt="Gway" width="96" /></a></td>
<td><b><a href="https://gway.dev/sign-up?aff=8j8f">Gway</a></b> — an API platform focused on AI video and multi-image reference generation: Seedance 2.0 / 2.5, Wan 3, MiniMax and other mainstream models, OpenAI-compatible, pay-as-you-go. Nomi has no built-in preset for it yet; click <b>Let AI connect it for me</b> and Claude Code or Codex wires it in with your key. Thanks to Gway for sponsoring Nomi! <i>(The Gway links carry a referral code.)</i></td>
</tr>
</table>

## Why Nomi

Relays, official APIs, ComfyUI, and local models are cheap. Commercial AI video products often run the very same models and charge several times more.

Nomi gives you a pro-grade workflow on top of **your own** models. You pay your provider directly, at their price. Even the agent runs on the model you pick — no subscription, no markup.

## Watch the film

Every screen in the film is Nomi's real UI, and every image and clip in it was generated with Nomi.

## What you can do

### Just ask — the agent works on your canvas

Describe the film you want. The agent reads your canvas, splits the story into shots, generates keyframes, turns them into video, and arranges the timeline. Everything it makes lands on the canvas, where you can see it and change it.

- **Ask first** (default). Undoable edits like rewriting text or placing nodes happen directly. Anything that generates, or cannot be undone, waits for your confirmation first.
- **Auto-run**. Generation starts right away, with no confirmation each time. If one shot keeps failing, or a generation falls outside the plan, it stops and asks you. You can press Stop at any time. Generating from a storyboard plan in your document still asks once per batch. In this mode, irreversible actions are still confirmed every time.

### Direct every shot

The storyboard puts each shot on one row — prompt, first frame, model, duration. Lock a reference card for a character or a place, and every shot that uses it keeps the same face.

### A 3D director you can hold in your hand

Pose characters, place cameras, and use your phone as the viewfinder. The frames you capture go straight back onto the canvas.

### Any model, per shot

Seedance, Kling, Wan, Hailuo, Nano Banana, GPT Image and more — through APIMart, Kie.ai, Volcengine, ModelScope, a Dreamina membership, any OpenAI-compatible relay, or your local ComfyUI. Swap the model on a single shot and generate another take.

### New model today, in Nomi today

When a new model ships, click **Let AI connect it for me** and let Claude Code or Codex wire it in. It looks up the endpoint, parameters and model IDs, has you paste your key on Nomi's own page (the assistant never sees it), runs one real test, and lists the model once it works.

### Yours

A project is a plain folder on your disk: canvas, storyboard, timeline, every generated file, and the exported film. No account. Nothing is sent by default; anonymous usage statistics are opt-in (Settings → Privacy & diagnostics) and can be turned off any time. The code is AGPL-3.0.

**Next up: AI editing.** Nomi is heading toward one studio for everything you make with AI — come build it with us.

## Download

| System | Build | Download |
|---|---|---|
| macOS | Apple Silicon | [Nomi-mac-arm64.dmg](https://github.com/aqm857886159/Nomi/releases/latest/download/Nomi-mac-arm64.dmg) |
| macOS | Intel | [Nomi-mac-intel.dmg](https://github.com/aqm857886159/Nomi/releases/latest/download/Nomi-mac-intel.dmg) |
| Windows | Windows 10 / 11 x64 | [Nomi-windows-setup.exe](https://github.com/aqm857886159/Nomi/releases/latest/download/Nomi-windows-setup.exe) |

Supported release targets are macOS arm64/x64 and Windows x64. Linux, Windows arm64, and macOS universal installers are not currently published.

<details>
<summary><b>First launch on macOS</b></summary>

The current macOS build is **not Apple Developer ID signed or notarized**, so macOS may block it on first launch. Only use the direct downloads above or links from the official Nomi website and GitHub repository.

1. Download the matching DMG, open it, and drag **Nomi** onto **Applications** in the window.
2. Open Nomi from Applications. If macOS says **“Nomi” Not Opened**, click **Done**, then open **System Settings → Privacy & Security**, scroll down to **Security**, click **Open Anyway** next to the Nomi message, and confirm. Since macOS 15, right-clicking the app and choosing **Open** no longer gets past this prompt; on macOS 14 and earlier it still works.

Only if macOS says Nomi is “damaged”, first confirm the installer came from an official Nomi link, then run:

```bash
xattr -dr com.apple.quarantine "/Applications/Nomi.app"
```

Do not disable Gatekeeper globally. To update, download the matching DMG, quit Nomi, then drag the new Nomi onto Applications and choose **Replace**.
</details>

<details>
<summary><b>First launch on Windows</b></summary>

The installer has no Authenticode signature. In the SmartScreen prompt, choose **More info** → **Run anyway**.
</details>

## Quick start

1. **Connect a model.** Pick APIMart or Kie.ai and paste one key — or add your own relay, OpenAI-compatible endpoint, or local ComfyUI. Rather not do it yourself? Hand [Let your AI connect Nomi](https://github.com/aqm857886159/Nomi/blob/main/docs/integrate-with-your-agent-en.md) to Claude Code or Codex.
2. **Say what you want to make.** Type it into the agent panel, or start from a story in the storyboard.
3. **Direct and export.** Keep the takes you like, arrange the timeline, export MP4.

> **Disclosure:** the APIMart link carries a referral code. You always pay providers directly with your own key at their price. Nomi never proxies or resells inference, and every provider can be swapped for your own endpoint.

More: [quick start](https://nomiaqm.com/en/quickstart) · [connect your first model (English)](https://github.com/aqm857886159/Nomi/blob/main/docs/guide/model-connection-en.md) · [user guide](https://github.com/aqm857886159/Nomi/blob/main/docs/user-guide.md) · [providers](https://github.com/aqm857886159/Nomi/blob/main/docs/provider-integration.md) · [CLI + MCP](https://github.com/aqm857886159/Nomi/blob/main/docs/guide/capability-core-cli-mcp.md)

## Use Nomi from your own agent

Nomi ships an MCP server with 24 MCP tools, so Claude Code, Codex, or Cursor can drive it — generate, arrange, and edit — while reusing the credits that come with your agent subscription. See [Let your AI connect Nomi](https://github.com/aqm857886159/Nomi/blob/main/docs/integrate-with-your-agent-en.md).

## Community

- Questions, workflows, what's next: [GitHub Discussions](https://github.com/aqm857886159/Nomi/discussions)
- Bugs and feature requests: [GitHub Issues](https://github.com/aqm857886159/Nomi/issues)
- Release notes and short demos: [X / Twitter](https://x.com/sdf297417627618) · [Bilibili](https://www.bilibili.com/video/BV1Lf8b6nEjf/)

WeChat users can scan to join the user group (left). If the group code has expired, add the maintainer (right) at **TZ857886159**.

  &nbsp;&nbsp;

Hit a bug? The code is open — send the error and the [issue-fix prompt](https://github.com/aqm857886159/Nomi/blob/main/docs/guide/codex-issue-fix-prompt-en.md) to Claude Code or Codex, and it can often patch it for you. Anything everyone runs into, tell us and it goes into the mainline.

## For Teams

**Custom builds**, **Integrations**, **AGPL-compliant deployment**, and **Ongoing iteration** for teams that want Nomi inside a real production workflow. [Discuss a project](https://github.com/aqm857886159/Nomi/issues/new?template=business_inquiry.yml) — the form is public, so share only a non-confidential summary and never post credentials, private contact details, budget details, or NDA-protected information.

## Developers

Requires Node.js 20+ and pnpm.

```bash
git clone https://github.com/aqm857886159/Nomi.git
cd Nomi
corepack enable
pnpm install
pnpm dev
```

```text
electron/    Electron main process, local runtime, storage, and model calls
src/         React + Vite + Tailwind workbench
skills/      Skill Pack v2; see docs/skill-pack-format.md
```

Useful checks: `pnpm run test` · `pnpm run typecheck` · `pnpm run gates`

Research tooling (searching what creators say on Douyin / Xiaohongshu / Bilibili / X) reads its key only from the `TIKHUB_API_KEY` environment variable — see [`docs/research/tikhub-api-notes.md`](https://github.com/aqm857886159/Nomi/blob/main/docs/research/tikhub-api-notes.md).

## Contributing

Bug reports, feature proposals, documentation, and code contributions are welcome. Contributors do not need to sign a CLA; contributions are accepted under AGPL-3.0-only.

- [Report a bug](https://github.com/aqm857886159/Nomi/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/aqm857886159/Nomi/issues/new?template=feature_request.yml)
- [Ask a question or share an idea](https://github.com/aqm857886159/Nomi/discussions)

## License

Current releases are licensed under AGPL-3.0-only; historical releases published under Apache-2.0 keep their original license.

See [LICENSE](https://github.com/aqm857886159/Nomi/blob/main/LICENSE). Paid services can include AGPL-compliant custom development, integration, deployment, training, and ongoing iteration. Nomi does not offer a closed-source distribution that withholds the corresponding source code.

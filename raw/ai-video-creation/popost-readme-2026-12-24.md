# Popost README update (excerpt), 2026-12-24

> Source: https://github.com/PopostAI/popost (README.md and LICENSE at commit 76220f6, 2026-12-24)
> Collected: 2026-12-25
> Published: repository created 2026-11-19

> **Note:** Popost is under Apache 2.0 plus additional restrictive terms from CLIPCAT AI LTD (unchanged since the 2026-12-21 snapshot), and the README is mostly galleries, so this is an excerpt of the sections that changed or are newly cited. GitHub metadata at collection: 10772 stars, 650 forks, TypeScript, created 2026-11-19, last push 2026-12-24.

---

## Bring viral image and video creation into your agent

Popost is a social content remake and creation Skill for **20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy**. Describe what you want in your agent and share the reference link, your topic, and your assets. For both videos and image posts, the agent analyzes the reference, creates your version, and delivers finished media and a project you can keep editing.


## Install once. Start with a link next time.

Send this instruction to Codex, Claude Code (CC), DSH, WorkBuddy, or another agent that supports Skills and command-line tools:

<!-- install:start -->
```text
npm install -g popost && popost install — help me install Popost and remake viral content.
```
<!-- install:end -->

A standard npm install then keeps itself up to date in the background (new patch and minor releases, checked against the registry before they are installed; only Skill copies that already exist are refreshed; `popost update` does it on request, `POPOST_NO_AUTO_UPDATE=1` turns it off).

Then send a reference and a simple brief:

```text
Reference video: POST_LINK

<summary>Requirements and installation in other agents</summary>

Requires Node.js <code>^20.19.0 || >=22.12.0</code>. Video production also needs FFmpeg and Chrome/Chromium; the agent checks the environment first. The installer finds the agents on your machine by itself: Codex, Claude Code, WorkBuddy, DSH, Gemini CLI, Cursor, OpenCode, Qwen Code, Kimi Code, Copilot CLI, Kiro, Trae, Qoder, Antigravity, Hermes and more. When it recognises none, it still installs into the shared <code>~/.agents/skills</code> directory most agents read; for an agent that keeps skills elsewhere, use <code>popost install --dir &lt;skills directory&gt;</code>.

See the [Skill instructions](./skills/popost/SKILL.md) or use the [web app](https://popost.ai).

</details>

## Before you start

**What does it cost?**

Popost itself is free to use. Your local agent and model services have their own accounts and fees. For image generation, video generation, and text-to-speech (TTS), you can use Popost-hosted models, configure a supported service with your own API key, or use models available in your host agent. Share the service name and API documentation with your agent so it can set up the connection. [Provider guide](./skills/popost/references/providers.md)

**Which agents work?**

20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. Your agent needs to read Skills and run command-line tools. The installer finds the supported agents on your machine automatically and falls back to the shared <code>~/.agents/skills</code> directory; use <code>popost install --dir &lt;skills directory&gt;</code> for an agent that keeps skills elsewhere. Keep working with your existing conversation and assets.

<a id="supported-platforms"></a>

**Can I use video and image-post links from major social platforms?**

Popost currently supports links from TikTok, Douyin, Xiaohongshu, Instagram, X, YouTube, Threads, LinkedIn, Reddit, Bilibili, Lemon8, Kuaishou, WeChat, and Weibo. Run `popost link platforms` for the current list as more platforms are added. Available content depends on public access and the parser. Local videos, images, and screenshots also work.

**Can everything be edited directly?**

Separate text, layers, captions, and exposed timeline properties remain editable. Details baked into image or video pixels, such as a face or printed packaging, need an asset edit or regeneration.

**Do I need a Popost account?**

Local editing and export can work independently. Your agent guides you through connecting an account for hosted parsing, models, saved inspiration, and cloud sync.


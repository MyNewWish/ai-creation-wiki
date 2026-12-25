# Agent Reach (Panniantong/Agent-Reach): English README snapshot

> Source: https://github.com/Panniantong/Agent-Reach (docs/README_en.md at commit af15a76, 2026-12-24)
> Collected: 2026-12-25
> Published: repository created 2026-02-24

> **Note:** MIT, so the English README is snapshotted with image tags dropped and the sponsor, star-request, contact, community-group (Discord / WeChat QR), friends and star-history sections removed. GitHub metadata at collection: 123630 stars, 11260 forks, created 2026-02-24, last push 2026-12-24.

---


<h1 align="center">👁️ Agent Reach</h1>

<p align="center">
  <strong>Give your AI real access to Reddit threads, YouTube transcripts, and XiaoHongShu (RedNote) — beyond web search</strong>
</p>

<p align="center">
  Free &amp; open source for Claude Code, Codex, Cursor, OpenClaw, and other local agents<br>
  Using ChatGPT or Claude on web/mobile? Try <a href="https://agent-reach.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_content=hero">Agent Reach Cloud</a> with zero local setup
</p>

<p align="center">
</p>

<p align="center">
</p>

<p align="center">
  <a href="#free-local-install">Free Local Install</a> · <a href="https://agent-reach.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_content=nav">Cloud</a>
</p>

<p align="center" dir="ltr">
  <a href="../README.md">简体中文</a> &ensp;
  <strong>English</strong> &ensp;
  <a href="README_ja.md">日本語</a> &ensp;
  <a href="README_ko.md">한국어</a> &ensp;
  <a href="README_es.md">Español</a> &ensp;
  <a href="README_pt-BR.md">Português&nbsp;(Brasil)</a> &ensp;
  <a href="README_ar.md">العربية</a>
</p>

<p align="center">
</p>

---

## Why Agent Reach?

Most AI assistants already include web search, yet they still hit a wall on:

- **Community threads & login-gated pages**: full Reddit discussions and comments, X posts and profiles, job descriptions, and other pages behind a login wall.
- **What's inside video & audio**: YouTube and Bilibili transcripts, plus speech-to-text for YouTube videos and podcasts.
- **Clean structured context**: GitHub repos, issues and PR discussions, forum threads with replies, and live market quotes — already cleaned up.
- **Chinese platforms (cross-language bonus)**: XiaoHongShu (RedNote), Bilibili, V2EX, and Xueqiu, where general web search barely scratches the surface.

Once connected, you don't need to remember any commands — just ask your AI in plain English:

- "Search Reddit for honest reviews of Notion vs. Obsidian, including the top comments, and summarize the pros and cons."
- "Pull the transcript from this YouTube video and give me the key takeaways."
- "Check XiaoHongShu (RedNote) and Bilibili to see how Chinese users are reviewing this product right now."

---

## Two Ways to Use It

| | Open Source (this repo) | Official Hosted [Agent Reach Cloud](https://agent-reach.ai/?utm_source=github&utm_medium=readme&utm_content=two_ways) |
|---|---|---|
| **Best for** | Local agents; you don't mind signing in with your own accounts | Zero local setup, no secondary accounts, or web/mobile/cloud agents |
| **Where it runs** | On your own computer | Hosted and operated by the Agent Reach team |
| **Platforms** | 14 channels (see table below) | Covers mainstream platforms plus TikTok, Douyin, WeChat Official Accounts & Channels, and 60+ sources ([full list](https://agent-reach.ai/guide?utm_source=github&utm_medium=readme&utm_content=two_ways#tools)) |
| **Accounts & privacy** | Read-only; logins stay on your machine, never uploaded, password managers never touched | **Never touches any of your platform accounts** |
| **Pricing** | Free forever (MIT open source) | Pay-as-you-go, no subscription; credits never expire, charged only on successful calls — empty results, errors, and 24-hour cache hits are free ([billing & pricing](https://agent-reach.ai/guide?utm_source=github&utm_medium=readme&utm_content=two_ways#billing)) |

### 1. Free Open Source (recommended for local agents)

Send this message to your agent (works for both first-time install and upgrades):

```
Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

See [Free Local Install](#free-local-install) below for what to expect.

### 2. Official Hosted Cloud (zero setup / works on web & mobile)

For agents that support remote MCP, send this message — it configures the connection, opens the authorization page for you to approve, and runs a free connection check only (no paid queries):

```
Set up Agent Reach Cloud using https://agent-reach.ai/llms.txt?utm_source=github. Open the authorization page for me to approve, then verify the connection with a free account check only.
```

> Using **ChatGPT** or **Claude** on web/mobile where the AI can't edit settings automatically? Add the remote MCP URL `https://agent-reach.ai/mcp/` manually in your app's Connectors / Apps settings and approve via OAuth — see the [Web Agents OAuth guide](https://agent-reach.ai/guide?utm_source=github&utm_medium=readme&utm_content=two_ways#web) (HTTP API keys are also supported).

<details>
<summary>Which personal agents are supported? (Click for the full verified list)</summary>

- **Local / open-source personal & coding agents (work with both open source and Cloud)**: **Claude Code**, **Codex**, **Cursor**, **OpenClaw**, **WorkBuddy**, and any agent that supports MCP or running local commands.
- **Cloud & desktop personal agents (connect to Agent Reach Cloud via remote MCP / custom connectors)**: **Grok Bot**, **Meta Muse** (and Muse Code), **Claude** (Claude Cowork / Desktop / Web), **ChatGPT**, **Manus**, **Perplexity Computer**, and more.

</details>

---

## Open-Source Supported Platforms

This table reflects the current open-source release.

| Channel | Level | What it does | Needs |
|---|---|---|---|
| github | default | search repos, read a repo/README, read issues and PRs with comments | nothing |
| youtube | default | video info, search, subtitles, speech-to-text | nothing; speech-to-text needs a Groq or OpenAI key |
| web | default | web search, page reading (fallback) | nothing |
| v2ex | default | V2EX (Chinese tech forum) — hot topics, nodes, topics with replies, users | nothing |
| bilibili | default | Bilibili (Chinese video platform) — search, video info, trending, subtitles | nothing; subtitles need a login (QR scan) |
| reddit | optional | search posts, read text/comments, browse a subreddit | login |
| linkedin | optional | search jobs, read job details | public jobs need nothing; in-site search needs a login |
| xiaohongshu | optional | XiaoHongShu (RedNote) — search notes, read text, view comments | login |
| xueqiu | optional | Xueqiu (Chinese stock community) — real-time quotes, stock search, hot posts, hot stocks | quotes need nothing; hot posts and stocks need a login |
| boss | optional | BOSS Zhipin (Chinese job board) — job and JD search | login |
| xiaoyuzhou | optional | Xiaoyuzhou (Chinese podcast app) — podcast transcription | Groq key |
| twitter | experimental | search tweets, profiles, user tweets, threads | login |
| facebook | experimental | search, profiles | login |
| instagram | experimental | user search, profiles, user posts | login |

- **default**: works right after install; you can remove one, and updates won't add it back.
- **optional**: say "add XX" to turn it on; whatever it needs is installed for you.
- **experimental**: works, but the platform fights automation harder and it can break at any time.

> Need TikTok, Douyin, WeChat Official Accounts/Channels, or zero local setup? [Agent Reach Cloud](https://agent-reach.ai/?utm_source=github&utm_medium=readme&utm_content=platforms) adds 60+ hosted data sources → [see the full platform list](https://agent-reach.ai/guide?utm_source=github&utm_medium=readme&utm_content=platforms#tools).

---

## Free Local Install

Send this to your agent:

```
Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

Whether you're installing or upgrading, this one message is all you need.

The agent does the rest. Along the way you may be asked to:

- **Let it run commands**: if the agent says it can't run commands, turn on command execution in its settings.
- **Allow installing uv**: uv is a small tool that installs command-line programs; no admin password needed. The agent installs it first if it's missing and tells you.
- **Pick optional channels**: afterwards the agent tells you what works now (web, YouTube, GitHub, V2EX, Bilibili) and what else you can add. Pick now, or later just say "add XiaoHongShu (RedNote)" and your agent sets it up for you.

About logins: some platforms reuse the logins already on your computer. Want a specific account instead, such as a secondary one? Just tell your agent. The agent never logs in for you and never asks for your password.

> ⚠️ The PyPI package named `agent-reach` is NOT this project. Don't install it from PyPI; use the GitHub URL in install.md.

---

## After Install: Managing It

Everything Agent Reach installs (each channel's tools, logins and settings) lives in one folder on your computer (`~/.agent-reach/`) instead of being scattered around. That makes upgrading, managing and removing it easy: one sentence does it.

Just tell your agent in plain words:

| You say | What it does |
|---|---|
| "How is Agent Reach doing?" | tells you which channels work right now, and which worked before but broke since |
| "Add XiaoHongShu (RedNote)" / "Remove XiaoHongShu (RedNote)" | turns it on and installs what it needs / turns it off and clears its login and private tools |
| "My XiaoHongShu (RedNote) login expired" / "Switch accounts" / "Log out" | opens a login window where you sign in yourself / clears that site's login |
| "Upgrade Agent Reach" | updates the program and every channel's tools in one go, and tells you anything left to do |
| "Uninstall Agent Reach" | lists what would be removed first, and removes it once you confirm |
| "Let my other AI use it too" | gives that AI its own copy of the instructions |

When something goes wrong, your agent tells you which platform, why, and what to do next. Common problems: [troubleshooting.md](troubleshooting.md).

<details>
<summary>Manual CLI commands (optional, for developers)</summary>

```bash
agent-reach channels                          # which channels exist and what each can do
agent-reach youtube search "LLM agents"       # agent-reach <channel> <action> [args]
agent-reach read https://www.v2ex.com/t/123   # picks the channel from the link
```

</details>

---

## Security

- **Read-only**: it searches and reads; it never posts, comments, likes or sends messages.
- **Logins stay on your machine — never uploaded, password managers never touched.** Login channels run in Agent Reach's own background browser (no pop-up windows, accessible only on this computer). The first time a site is used, that single site's login is copied over from Chrome while leaving your browser unchanged; when fresh sign-in is needed, a dedicated window opens for you to sign in yourself. The agent never logs in for you or asks for your password. Details: [session setup](../agent_reach/skill/references/sessions.md).
- **Use a secondary account.** The reused login is usually your main account, and platforms may restrict accounts used for automation. To switch, just tell your agent.
- **Prefer not to use your own accounts at all?** Use [Agent Reach Cloud](https://agent-reach.ai/?utm_source=github&utm_medium=readme&utm_content=security) — operated by the Agent Reach team, it never touches any of your platform accounts.
- **Never paste keys into a chat**: run `agent-reach configure groq-key` in your own terminal to enter one.

### 🗑️ Uninstall

Tell your agent "Uninstall Agent Reach". It lists what would be removed first and removes it once you confirm. Only what Agent Reach installed is removed; your other files and browsers stay. At the end it tells you how to remove the program itself.

---

## Credits

[OpenCLI](https://github.com/jackwener/opencli) · [bili-cli](https://github.com/public-clis/bilibili-cli) · [boss-agent-cli](https://github.com/can4hou6joeng4/boss-agent-cli) · [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [Jina Reader](https://github.com/jina-ai/reader) · [Exa](https://exa.ai)

## Official Website & Package Disambiguation

- **Only official website & hosted MCP**: [**`https://agent-reach.ai`**](https://agent-reach.ai) is the only official website and remote MCP domain for Agent Reach. Any lookalike domains (such as `agentreach.cfd`, `agentreach.net`, etc.) are unrelated third-party sites — do not enter API keys or make payments on unofficial sites.
- **PyPI same-name package**: The PyPI package `agent-reach` is a separately maintained, unrelated project — do not install from PyPI via `pip`. To install this project locally, use the official GitHub Release (`uv tool install https://github.com/Panniantong/Agent-Reach/releases/latest/download/agent-reach.zip`, or see [docs/install.md](install.md)); to connect with zero local setup, use [**`https://agent-reach.ai`**](https://agent-reach.ai).

## No token or crypto affiliation

Agent Reach has no official token, coin, investment product, fee-claim program, wallet connection, or Solana/Pump.fun project. Any crypto project using the Agent Reach name, GitHub URL, or author identity is not affiliated with this repository. Do not connect a wallet or claim fees based on messages, posts, or links that say otherwise.

## License

[MIT](../LICENSE)


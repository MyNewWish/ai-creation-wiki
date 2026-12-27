# Agent Reach: a read-only "reach layer" that lets coding agents read Xiaohongshu, Bilibili, YouTube, Reddit and more

> Sources: Panniantong/Agent-Reach English README and repository metadata, collected 2026-12-25; 冰河技术 (WeChat), "这个GitHub标星123K+的开源项目打通了AI闭环落地的最后一环", 2026-12-25
> Raw: [agent-reach-readme](../../raw/ai-coding-agents/agent-reach-readme.md); [2026-12-25-agent-reach-agent-reading-layer](../../raw/ai-coding-agents/2026-12-25-agent-reach-agent-reading-layer.md)
> Updated: 2026-12-27

## Overview

Agent Reach (Panniantong/Agent-Reach, **MIT**) gives a local coding agent (Claude Code, Codex, Cursor, OpenClaw, WorkBuddy and others) **one CLI for reading platforms its built-in web search can't reach**. These are content behind login walls, video subtitles, Chinese vertical communities, and pages that need cleaning into structured data. It makes no model and doesn't replace the agent; it's the access layer.

**Status at collection:** 123630 stars, 11260 forks, created 2026-02-24, last push 2026-12-24. There's also a paid hosted version, Agent Reach Cloud at agent-reach.ai, which adds more sources (Douyin, TikTok, WeChat articles…) without using your accounts.

## Channels in the open-source version

| Tier | Channels | Needs |
|---|---|---|
| **Default** | Bilibili (search, video info, subtitles), V2EX, GitHub (repos, issues, PRs), YouTube (info, search, subtitles), web search and reading | nothing; Bilibili subtitles need a QR login; YouTube speech-to-text needs a Groq or OpenAI key |
| **Optional** | Xiaohongshu, Xueqiu, BOSS Zhipin, Xiaoyuzhou (podcast transcripts), LinkedIn, Reddit | a login or a key |
| **Experimental** | X/Twitter, Facebook, Instagram | a login; may break at any time |

You use it in plain language: ask for real Xiaohongshu reviews and their top comments, a summary of a Bilibili or YouTube video from its subtitles, or a comparison of what Reddit and V2EX say about a tool.

## The design idea: fallback chains, not hard-coded scrapers

Scrapers die when platforms change. Agent Reach gives **each action an ordered list of backends**, tried in turn:
- reading a Bilibili video tries `bili-cli` first, then the public API;
- reading a web page tries Jina Reader, then Exa.

When an upstream tool breaks, the list moves on and the agent's call stays the same. The project calls this a **capability layer** that does health checks, routing and fallback. It's a pattern worth copying for any agent tool that depends on fragile third-party access.

## Install

- **Have your agent install it.** Send your agent the install link (`docs/install.md` on GitHub). It checks the environment, installs dependencies, sets up the default channels and reports what's ready. Upgrading uses the same line, and asking it to add a platform such as Xiaohongshu turns on that channel.
- **One folder:** config and logins live in `~/.agent-reach/`. Uninstalling lists what will be removed before removing it.
- **Not the PyPI package.** The PyPI package named `agent-reach` is an **unrelated project**, so don't `pip install` it. For a manual install, use the GitHub Release.
- **One official domain:** agent-reach.ai is the only official site and remote MCP domain; lookalike domains are third-party. The project has **no token or crypto affiliation**.

## Security model and cautions

- **Read-only.** It never posts, comments, likes or messages, which separates it from account-farming tools.
- **It reuses your Chrome login.** The first time a site is used, that one site's cookie is copied from Chrome. Your browser and password store stay untouched, and logins stay on your machine. Everything runs in one headless browser that only your computer can reach.
- **Use a secondary account.** The copied login is usually your **main** account, and platforms may restrict accounts used for automation. The README itself says so.
- **Platform terms still apply.** Scripted reading of logged-in content can break a site's terms and trigger detection. That's your risk, not the tool's.
- **Keys go in the terminal, never in the chat.** Run `agent-reach configure groq-key` for speech-to-text keys.
- **Mind people's privacy.** Comments and posts belong to real people, so collect only what the research needs.

## Where it fits

- For research before making content, Agent Reach covers reading. [Monid Free TikTok API](../content-tools/monid-free-tiktok-api.md) is a hosted alternative just for TikTok data.
- It installs from a remote instruction file, so treat it like any agent skill: read what it runs. See [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).

## See Also

- [Monid Free TikTok API](../content-tools/monid-free-tiktok-api.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)
- [Agent reverse-engineering toolchain](agent-reverse-engineering-toolchain.md)
- [CreatorHub](../content-tools/creatorhub.md)
- [Context Mode](context-mode.md): hooks + sandbox + local SQLite index keep raw tool output out of the agent context (ELv2)
- [Open-source Skydive alternatives](skydive-open-source-alternatives.md): voice-and-screen agents that control the whole computer
- [Always-on AI employee guide](always-on-ai-employee-guide.md): scheduled agent with job description, scoring rubric, dedup and a 7-day trial

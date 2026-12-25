# 麦田 Maitian (mdldm-maitian): an agent-driven, semi-automatic publishing hub for seven platforms

> Sources: 麦当 mdldm, mdldm-maitian GitHub README and repository metadata, collected 2026-12-22; Ollana (WeChat), "推荐一个自媒体运营系统开源项目", 2026-11-19
> Raw: [maitian-readme](../../raw/content-tools/maitian-readme.md); [2026-11-19-maitian-self-media-operations-system](../../raw/content-tools/2026-11-19-maitian-self-media-operations-system.md)
> Updated: 2026-12-25

## Overview

麦田 Maitian (CzzzzzzJ/mdldm-maitian, MIT) is a local workbench for **one person who publishes each video to six or seven platforms**. At collection it had 3285 stars and was created 2026-11-14. The supported platforms are:

- domestic: Bilibili, Douyin, Xiaohongshu, WeChat Channels (视频号), and optionally Kuaishou;
- overseas: YouTube, X, Instagram;
- your own site.

Its one-liner: tell your AI agent "整理发布" (prepare the release), and one episode is filled in on seven platforms, with the data coming back every day.

It has three parts:

| Part | Job |
|---|---|
| **Publish skill** (`skills/maitian-publish/SKILL.md`) | Claude Code or Codex watches the cut and writes per-platform copy, covers and a `publish.json`, then validates them |
| **麦田发布助手** (Chrome extension; separate repo, Apache-2.0) | per-platform adapters: open the upload page, upload video and cover, fill copy, set a schedule |
| **麦田 hub** (this repo) | distribution plan, scheduling, de-duplication, waiting for your click, fetching links, collecting data, dashboard, Feishu notifications |

## Three deliberate limits

- **No platform passwords stored.** It drives a dedicated Chrome that you logged into yourself, over the Chrome DevTools Protocol (CDP), using real mouse clicks rather than `element.click()`.
- **The four big Chinese platforms are filled in, never published.** Bilibili, Douyin, Xiaohongshu and WeChat Channels stop at a filled form. **You click Publish yourself**, and the daemon reminds you, at most once every 20 minutes. X, YouTube, Instagram and your own site are submitted automatically after the copy and schedule are read back and checked.
- **Data stays local.** It uses SQLite, and the web pages need a password. The README notes that the installer, error notices and empty conversion page carry a UTM-tagged link to the author's course site, which can be turned off with `learnLinks` in config.

## What it does

The README uses a farming metaphor (麦田 means "wheat field"):

- **Sowing (publish).** It reads an episode folder (final cut, covers, per-platform copy, schedule) and fills the platforms **in batches**, so uploads don't fight over bandwidth. **De-duplication** skips platforms already done, and checks X, YouTube Studio, Instagram and your site for an existing post of the same title.
- **Growth (data).**
  - Views, engagement and followers for every platform are collected daily, and every 6 hours during an episode's first three days.
  - A review card appears on days 1, 3 and 7, comparing with the previous episode at the same age (day N against day N). A weekly report comes every Monday.
- **Harvest (conversion, optional).** Your own site reports sign-ups, memberships, orders and revenue per channel and episode, through `utm_campaign=<theme>-<number>`. You have to adapt `src/site.mjs` to your site; the example is the author's own course site.
- **Around it:**
  - a calendar from last week to two weeks ahead, and an archive per episode;
  - Feishu cards for every event, and optional Bitable sync;
  - a cloudflared tunnel with Cloudflare Access or a Feishu-code login;
  - an iPhone Scriptable widget;
  - a demo mode with fake data.

## Platform pitfalls (from the README)

This section is worth reading even if you never install it:

- **Upload each video once per platform.** Re-uploading is the surest way to trigger anti-abuse checks.
- **Xiaohongshu:**
  - Take the most conservative path: read only what is rendered, scroll and click like a person, never call its APIs from the page, and stay low-frequency.
  - **Final cuts must be faststart** (moov atom at the front). Otherwise Xiaohongshu reports no video stream and Douyin shows no form.
- **WeChat Channels may change your schedule.** It has been seen moving a post by +2 hours, so `sync` compares the platform's time with the plan and alerts on a mismatch.
- **YouTube:** if the upload dialog is closed, the video may already be scheduled, so check Studio before concluding it failed.
- **If a dedicated-Chrome tab hangs,** close it via `curl 127.0.0.1:9333/json/close/<id>`.

## Setup and costs

- **Requirements.** Node.js ≥ 22.5 (for the built-in `node:sqlite`) and Google Chrome. The macOS install is one line. Windows is community-contributed, with its own installer, login autostart via Task Scheduler and four double-click launchers.
- **Zero npm dependencies.** The article calls this a supply-chain advantage; compare [agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md).
- **Graded onboarding** (per the article):
  - L1, data only: about 30 minutes;
  - L2, distribution: another hour;
  - L3, conversion: depends on your site.

**Weaknesses the article lists:**

- It needs an **always-on desktop with a GUI Chrome**, not a headless server; sleep or a dropped network breaks runs.
- It is fragile to platform redesigns, though adapters update through the extension.
- It is semi-automatic by design.
- Automating creator back-ends carries **account and terms risk**, which falls on you.
- It is single-user, with one password.
- At the time of the article there were no tests or CI, and no backup or export for the SQLite data.
- Folder and naming conventions are strict (`成片.mp4`, two cover ratios, fixed Markdown sections).

## Compared with

| | 麦田 | [AiToEarn](aitoearn.md) | [CreatorHub](creatorhub.md) |
|---|---|---|---|
| Focus | publish one person's videos, then measure and attribute | agent-driven publishing, engagement and paid promotion | account matrices, scraping, downloads |
| Final publish on Chinese platforms | human click | automated | — |
| Stack | Node built-ins, dedicated Chrome over CDP, SQLite | larger service stack | Python web panel |

## See Also

- [AiToEarn](aitoearn.md)
- [CreatorHub](creatorhub.md)
- [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md)
- [Popost](../ai-video-creation/popost.md): remake viral posts before publishing them
- [CupCat](cupcat.md): local studio for chat editing, six-platform streaming and stats; every final publish click is yours
- [CatBox](../ai-coding-agents/catbox.md): the workspace CupCat runs in
- [The one-person creative business](one-person-creative-business.md): Dan Koe's 2027 thesis, the business case behind solo AI content pipelines
- [Monid Free TikTok API](monid-free-tiktok-api.md): unofficial third-party API for public TikTok search, stats, comments and transcripts

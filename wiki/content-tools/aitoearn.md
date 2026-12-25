# AiToEarn: agent-driven publishing, engagement and paid promotion across 14+ platforms

> Sources: yikart/AiToEarn GitHub README and repository metadata, collected 2026-12-21
> Raw: [aitoearn-readme](../../raw/content-tools/aitoearn-readme.md)
> Updated: 2026-12-25

## Overview

AiToEarn (yikart/AiToEarn, MIT, 30780 stars at collection) is a "one-stop AI content monetisation platform". Its four agent capabilities are **Monetize · Publish · Engage · Create**. It targets one-person companies, creators and brands posting to:

- Chinese platforms: 抖音, 小红书, 快手, B站, 视频号 and 公众号;
- overseas platforms: TikTok, YouTube, Facebook, Instagram, Threads, X, Pinterest and LinkedIn.

It works three ways:

- a hosted web app at aitoearn.cn (China) or aitoearn.ai (international);
- an MCP server plus plugins for Codex, 豆包, DeepSeek Harness, WorkBuddy and a generic skill;
- self-hosting with Docker.

## The four capabilities

| Capability | What it does |
|---|---|
| **Create** | The agent calls video models (Grok, Veo, Seedance), translates and edits video, and makes image posts with Nano Banana and similar models. It can generate batches in parallel for an "account matrix". |
| **Publish** | One-click posting to 14+ platforms, scheduled on a single calendar. |
| **Engage** | A browser extension auto-likes, saves and follows, writes AI replies to comments, spots buying signals such as requests for links or how to buy, and monitors brand mentions. |
| **Monetize** | A marketplace where creators take paid promotion tasks from merchants, settled by results: CPS (per sale), CPE (per engagement) or CPM (per thousand views). Added in v2.1 with MCP support; offline merchants such as restaurants and gyms were added in v1.8. |

## Using it from an agent

1. **Get an API key** in settings.
2. **Add the MCP server.** The China URL is `https://aitoearn.cn/api/unified/mcp`; the international one is `https://aitoearn.ai/api/unified/mcp`. Authenticate with an `x-api-key` header. A key from one site returns 401 on the other.
3. **Authorise publishing channels with OAuth.** Each site is authorised separately.

The README's first-prompt example asks the agent to write a 小红书 post with three photos and publish it straight to your account.

## Self-hosting

- Run `docker compose up -d` after setting the required secrets, including `JWT_SECRET`. The app then serves on port 8080.
- The README strongly recommends **Relay**. It completes OAuth with 抖音, 小红书, TikTok and others using the project's **official credentials**, so you don't need your own developer accounts.
- Since v2.5, Relay is split into a Server Relay for platform authorisation and an AI Relay for the platform's AI models.
- **Trade-off:** a self-hosted install still depends on the vendor's credentials and servers for the hard part.

## Cautions

- **Automated engagement may break platform rules.** Auto-likes, auto-follows and AI comment replies at matrix scale are what many platforms' terms forbid. Check each platform's rules before turning Engage on.
- **Closed contribution model.** Issues are welcome, but external pull requests are not accepted. Despite the MIT licence, development is effectively vendor-led.
- **The README carries a paid sponsor ad**, for a video-generation API.

## Compared with neighbours

- [CreatorHub](creatorhub.md) is a local panel for monitoring, scraping and publishing. AiToEarn adds generation, engagement bots and a paid-task marketplace.
- [Popost](../ai-video-creation/popost.md) remakes one viral post as an editable project. AiToEarn mass-produces posts and distributes them.

## See Also

- [CreatorHub](creatorhub.md)
- [Popost](../ai-video-creation/popost.md)
- [Web game monetization platforms](../game-design-cases/web-game-monetization-platforms.md)
- [麦田 Maitian](maitian.md): semi-automatic seven-platform publishing hub that leaves the final Chinese-platform click to you
- [The one-person creative business](one-person-creative-business.md): Dan Koe's 2027 thesis, the business case behind solo AI content pipelines
- [CupCat](cupcat.md): local studio for chat editing, six-platform streaming and stats; every final publish click is yours
- [Monid Free TikTok API](monid-free-tiktok-api.md): unofficial third-party API for public TikTok search, stats, comments and transcripts

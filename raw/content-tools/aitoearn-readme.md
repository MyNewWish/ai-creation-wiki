# AiToEarn README (excerpt)

> Source: https://github.com/yikart/AiToEarn (README.md at commit 625d43846ee5e1315e1177f166c9084540d075ee, 2026-12-21; repository metadata via GitHub search)
> Collected: 2026-12-21
> Published: unknown

> **Note:** MIT-licensed repository, but the README carries a sponsor advertisement with contact details and community links, so this is a paraphrased excerpt with names, numbers and short commands verbatim.

## Facts

- Repo metadata at collection: yikart/AiToEarn, 30780 stars, MIT, description "Let's use AI to Earn!". Licence file: MIT, Copyright (c) 2025 AiToEarn.
- Tagline: Monetize · Publish · Engage · Create — a one-stop AI content monetisation platform; AI agent automation helps one-person companies, creators, brands and enterprises build, distribute and monetise content.
- Platforms: China — 抖音, 小红书, 快手, B站, 视频号, 公众号; overseas — TikTok, YouTube, Facebook, Instagram, Threads, X, Pinterest, LinkedIn.
- Assistant plugins: dedicated packages for Codex, DeepSeek Harness and 豆包; WorkBuddy has a built-in expert; other assistants use the generic skill in `skills/aitoearn/`. Installer prompts take `--client` and `--edition cn` (aitoearn.cn, default) or `--edition ai` (aitoearn.ai). Calling AiToEarn tools needs MCP and OAuth authorisation; the two sites authorise separately.
- Monetize: creators sell content to complete merchant promotion tasks, settled by results: CPS (Cost Per Sale), CPE (Cost Per Engagement), CPM (Cost Per Mille).
- Publish: one-click distribution to 14+ platforms with a unified calendar.
- Engage: a browser extension automates likes, saves and follows, AI replies to comments, mines high-conversion signals such as requests for links or how to buy, and monitors brand discussion.
- Create: agent calls video models (Grok, Veo, Seedance), video translation and editing; image posts with Nano Banana and other image models; batch tasks generated in parallel for account matrices.
- Quick start: web app (aitoearn.cn / aitoearn.ai); MCP integration with an API key — China `https://aitoearn.cn/api/unified/mcp`, international `https://aitoearn.ai/api/unified/mcp` (SSE variants too); mismatched key and site gives 401; header `x-api-key`. Docker: `docker compose up -d` after setting required auth secrets and JWT_SECRET; then http://localhost:8080. Strongly recommends Relay, which borrows official credentials to complete OAuth with 抖音, 小红书, TikTok etc. without your own developer accounts.
- Changelog highlights: v0.1.1 (2025-02-26) first open-source version, one-click publishing to 小红书, 抖音, 快手, 视频号; v1.0.18 (2025-09-16) first overseas version; v1.3.2 (2025-11-12) first fully usable open-source version; v1.4.3 (2025-12-15) "All In Agent"; v1.8 (2026-02-07) offline merchant promotion; v2.1 (2026-03-26) content trading market and MCP; v2.4 (2026-05-21) HappyHorse 1.0 and Seedance 2.0 drafts; v2.5 (2026-06-23) Relay split into Server Relay (platform authorisation) and AI Relay (platform AI models), open platform.
- Issues welcome; external pull requests not accepted for now.
- Code layout: `project/aitoearn-backend`, `project/aitoearn-web`; Node.js 20.18.x badge.

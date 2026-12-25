# CreatorHub (multi-platform content workbench)

> Sources: 3441293738, 3441293738/creatorhub GitHub README (Chinese) and repository metadata, collected 2026-12-10
> Raw: [creatorhub-readme](../../raw/content-tools/creatorhub-readme.md)
> Updated: 2026-12-25

## Overview

CreatorHub (3441293738/creatorhub, Python) is a locally run web panel for managing content across many social and video platforms, aimed at Chinese creators and MCN teams. It handles:
- account matrices
- monitoring and scraping of posts, comments and danmaku (bullet comments)
- downloading media
- extracting transcripts with AI breakdown
- video remixing ("二创", derivative edits)
- cross-platform publishing and interactions such as DMs, likes and follows

Logins, the database and media files stay on your machine. The README is in Chinese; this summary is a translation.

## Platforms

Douyin, Xiaohongshu (RED), international Xiaohongshu (rednote), Kuaishou, WeChat Channels (视频号), TikTok, Bilibili, Instagram, Twitter/X, Facebook and YouTube. Notes:
- **WeChat Channels:** reading others' content and downloading video requires connecting the locally logged-in desktop WeChat.
- **TikTok:** publishing is limited to single videos.
- **Facebook and YouTube:** data is collected directly over the sites' own protocols (SSR, GraphQL, Innertube, `SAPISIDHASH`), falling back to an isolated browser.
- **YouTube downloads:** done with `yt-dlp` and FFmpeg.

## Tech and setup

- Stack: Python, FastAPI, SQLite, and browser automation through a Playwright-compatible interface (system Chrome/CDP, or Patchright).
- Install:
  - Windows: an installer for Windows 10/11 x64.
  - macOS and Linux: run from source with Python 3.10+ (`start.cmd` / `start.sh`).
- The panel opens at `http://127.0.0.1:8000`.

## License and caveats

- **Not OSI open source.** A custom "Source-Available" license applies; GitHub detects it as NOASSERTION.
  - Personal, non-commercial use is free.
  - Commercial internal use is also free of charge, but needs written confirmation from the author first.
  - Reselling, paid redistribution, rebranding or offering it as SaaS is forbidden without permission.
- The README warns users to follow each platform's rules and local law, and to respect copyright and privacy. Automated scraping and engagement may break platform terms of service.
- The README carries a residential-proxy sponsor and pushes users to WeChat/QQ groups for support. A remote "AI Doctor" service diagnoses uploaded, redacted log bundles.

## Repository facts (as of collection)

- 4908 stars; created 2026-07-03; last push 2026-12-10.
- [Popost](../ai-video-creation/popost.md): remake viral social posts into editable projects
- [AiToEarn](aitoearn.md): agent-driven publishing to 14+ platforms, engagement bots and paid promotion tasks
- [麦田 Maitian](maitian.md): local publishing and data hub for one creator across seven platforms
- [The one-person creative business](one-person-creative-business.md): Dan Koe's 2027 thesis, the business case behind solo AI content pipelines
- [CupCat](cupcat.md): local studio for chat editing, six-platform streaming and stats; every final publish click is yours
- [Monid Free TikTok API](monid-free-tiktok-api.md): unofficial third-party API for public TikTok search, stats, comments and transcripts
- [Agent Reach](../ai-coding-agents/agent-reach.md): read-only CLI so coding agents can read Xiaohongshu, Bilibili, YouTube, Reddit and more, with fallback chains

# doorlessai/explainer-video — README excerpt

> Source: https://github.com/doorlessai/explainer-video
> Collected: 2026-12-27
> Published: repository created 2026-12-06; last push 2026-12-26 (README at that commit)

> **Note:** MIT-licensed (Copyright (c) 2026 Crazy Mei). The README is very large (1358 lines, mostly an image catalogue), so this is an excerpt of the facts the wiki cites, not a snapshot; images, sponsor block and promotional links are dropped. GitHub metadata at collection: 7021 stars, MIT, package version 4.0.0.

## Facts the wiki cites

- Tagline: recreate the visual styles of 100+ viral YouTube channels in pure code, $0 AI video cost. One prompt, pick a style, get a finished 1080p MP4 with voice, captions and sound.
- 133 deterministic `Three.js`, `WebGL` and `Canvas` templates: 100+ inspired by YouTube explainer channels (Vox, Kurzgesagt, Fern, 3Blue1Brown and more) plus 33 for SaaS 3D launches, CLI demos and Shorts; 8 collections. Works with Claude Code, Codex, Google Antigravity and Cursor.
- Comparison table in the README: AI video models (Sora / Runway / Kling) garble text and cost $5 – $30 / video with retries; Remotion / Manim give crisp text but need hours of scaffolding; this skill gives crisp 1080p 3D and Canvas plus automated overlap QA at $0 API bills.
- Example styles: desktop-stickman-studio (inspired by @alanbecker), kurzgesagt-cosmos, teded-editorial-cutout, vox-halftone, llm-transformer-3d (3Blue1Brown), geopolitics-chokepoint (Johnny Harris), lemmino-noir-dossier, fern-3d-crime-room, machine-cutaway-3d, wealth-scale-skyscraper, saas-spatial-tour, macbook-3d-showcase.
- Install: `npx skills add doorlessai/explainer-video`, or clone and `npm install`, then symlink `skills/explainer-video` into `~/.claude/skills/` or `~/.codex/skills/`; `agy plugin install .` for Antigravity.
- Example prompt: a 25-second 16:9 film in the wealth-scale-skyscraper style with narration, captions, Foley and -14 LUFS 1080p MP4 output.
- FAQ: frames render deterministically in local headless Chromium, mixed locally via FFmpeg plus procedural Foley and free neural `edge-tts`. Automated `readcheck` QA checks text bounds and collisions. All 133 templates support `16:9` (1920×1080) and `9:16` (1080×1920). No GPU or Three.js experience required. Rendered MP4s are yours under MIT; YPP approval depends on the channel.
- Sister project: doorlessai/stickman-video-director (2D stick-figure storytelling).

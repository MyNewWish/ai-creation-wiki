# MotionHarness：专为 Agent 打造的视频动效精修工作台

> Source: https://mp.weixin.qq.com/s/EApiPNfrUC6A4EYwwHDvzQ (WeChat article by 土著哥聊AI)
> Collected: 2026-12-17
> Published: 2026-11-18

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names, commands and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## What it is

- MotionHarness (https://motionharness.top): a motion-graphics workbench for AI coding agents. The AI does not generate pixels; it writes animation code, and MotionHarness provides preview, timeline, markers, versions, export and packaging. "你负责当导演" — you direct, the agent writes code.
- Not live-action generation, not one-click finished video. It targets the problem of how ordinary people edit AI-written motion graphics.
- Positioning as stated: AI video generation is good from nothing but bad at precise edits; AE gives fine control but has a high bar; Remotion does video in code but you build the whole project yourself.
- Claims to save tokens: the agent no longer rewrites preview/export/timeline scaffolding each session.

## Project types

- Standard: two core files — `mh.json` (canvas size, duration, frame rate) and `src/scene.js` (the visuals). HTML, CSS, JS, Canvas, SVG and Three.js all work; no private animation API.
- Pro: code, parameters and assets stored separately; hand-tuned parameters are not written back into source, and the agent's later code edits do not overwrite them. Edit layers, parameters, keyframes, curves, template controls. Created from Studio's PRO button, which generates a prompt for the agent; the Standard project is kept.

## Setup

- Needs Node.js 22.15 以上 (22.15+), Chrome, and an agent that can run local commands and read/write files.
- Claude Code, Codex and Kimi Code have official hooks so markers sync automatically; Trae and other agents work by copying the marker prompt manually.
- Commands: `npm install -g @motionharness/cli`; `mh doctor`; `mh new ./my-motion`; `mh open ./my-motion --browser`.
- Windows pitfalls: `mh` not found (npm global dir not on PATH); PowerShell refusing `npm.ps1`/`mh.ps1` (use cmd or `npm.cmd`/`mh.cmd`). No admin rights or login needed locally.

## The author's test

- Article says the author made a 12 秒 (12-second) "周末计划" intro without touching AE or writing React. The prompt they quote asks for a 5 秒 intro, and the export reported is 5 秒, 150 帧 — the article is inconsistent on duration.
- Prompt began "先读 mh skill" (read the mh skill first), so the agent learns project structure, time contract and export commands instead of inventing an API. The agent chose plain DOM + CSS, not React.
- A good instruction covers theme, duration, aspect, visuals, rhythm; e.g. 1280 乘 720, 30 帧, dark background, orange accents, per-character title entrance.
- Studio: preview left, change list and versions right, timeline below; Chinese UI.

## Markers

- Click on the frame, type the change, press Enter, copy the read prompt, send to the agent, then check in Studio. A marker records time, on-screen coordinates and an automatic screenshot.
- Author's marker at 2 秒: "把标题改成橙色，副标题晚 0.3 秒出现" (title orange, subtitle 0.3 s later). The agent edited `src/scene.js`; only that spot changed.
- Every round of edits is in one version history: compare and undo.
- Tips: one change per marker; speak in positions and times ("标题在 1.2 秒从下方弹入，停留 2 秒"), not "make it classier"; save a version before big changes.

## Export and handoff

- Formats: MP4, HEVC, ProRes, GIF, WebP; also PNG sequence or WAV audio only. Preview and export share one timeline.
- Author's export: MP4, H.264, 1280 乘 720, 30 帧, 5 秒, 150 帧, 413KB.
- CLI: `mh render motion.mp4 --project ./my-motion`; `mh pack motion.vmg --project ./my-motion`; `mh unpack motion.vmg ./another-motion`. The author's `.vmg` package: 7 个文件, 23KB, source/config/assets included, integrity check passed.
- DaVinci Resolve bridge, macOS only.

## Limits

- Needs terminal, Node/npm and some agent experience. Version 0.1.x; platform packages published separately; Windows had PATH, PowerShell and cache issues. Pro needs pnpm 10 以上. Docs mainly English.
- Not for complex 3D characters, live footage or long-form editing; best for intros, lower thirds, data animation, product demos, talking-head packaging.
- The author says on Weibo it is currently completely free (目前完全免费); the site has no pricing page.

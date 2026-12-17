# OpenDesign TV：把短剧生产线搬上画布的开源 AI 影视工作台

> Source: https://mp.weixin.qq.com/s/1V9EQeJe0i44nDMyXn05Tg (WeChat article by AI导航)
> Collected: 2026-12-17
> Published: 2026-12-17

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- On 12 月 16 日 OpenDesign co-founder Tom Huang announced the open-source AI film workbench OpenDesign TV: an infinite canvas of storyboard cards and video clips that coding agents such as Codex, Claude Code and DSH can drag, connect and run. Repo github.com/nexu-io/opentv, Apache-2.0, desktop and browser versions.
- Each step (script breakdown, character lock, keyframes, shot video, lip-sync, subtitles) is a node in a directed graph; A/B branches, multiple takes side by side, rerun only a broken segment. Humans and agents share the same project state.
- Pipeline: script or template split into scenes and shots; lock characters and style so the same face holds across twenty shots; keyframe then a few seconds of video per shot, with repeated draws to compare; 3D white-box for shots that need fixed space; TTS voice, lip-sync, SRT subtitles; local FFmpeg mastering to 9:16 or 16:9 1080p. One storyboard can derive multi-language versions for ReelShort, DramaBox, 红果 (Hongguo) and TikTok without reshooting.
- Agents: 22 种编码 Agent (22 coding agents incl. Codex CLI, Claude Code, DeepSeek's DSH, WorkBuddy) read and write the canvas through 41 个 MCP 工具 (41 MCP tools). 17 个 Skill (17 skills) as director handbooks (shot building, three-second hooks, storyboard beats, character turnarounds).
- Models: gateway to 600 多个模型 (600+ models); 52 curated presets across video, image, voice and text, incl. MiniMax H3, HappyWan, MAGI-2, Seedance; BYO API keys (AtlasCloud, Fal, WaveSpeed, OpenRouter). The tweet's "no Seedance 2.5 needed" means the video model is swappable, not unnecessary.
- 60-second episode bill per README: closed cloud workbench 15–50 美元; Seedance 2.5 baseline 8.5 美元; open-source standard mix 3–5.1 美元; cheapest mix (MiniMax H3 + Nano Banana 3 keyframes) 1.5–3.5 美元. Model-call fees only, no rework or labour. The "10x cheaper" claim is the cheapest tier versus closed workbenches.
- 3D: the tweet's "built-in Rust Blender" is really Sculta, a Rust 3D white-box tool: a few lines describe a room, corridor or street lamp, producing a watertight .glb and front, side, top and isometric white-box views for multi-shot spatial consistency. Sculta is a separate npm package (GPL-3.0) called as an external subprocess; OpenDesign TV itself is Apache-2.0.
- Running: desktop installers in Releases; browser mode at 127.0.0.1:41730; MCP over stdio and local HTTP; per-task render timeout up to 1200 秒 (1200 seconds). "三十多万行" (300K+ lines) of open-source code.
- Corrections by the article: claims of having "open-sourced Higgsfield and LibTV" are wrong (both remain closed SaaS; this is an open implementation of similar capabilities); "一键百万播放" and "上架就能赚钱" are marketing.

# CupCat (哈基杯): a local AI video studio for editing by chat, multistreaming and cross-platform stats

> Sources: guigulaoshi, CupCat GitHub README, INSTALL.md, SECURITY.md, skill files and repository metadata, collected 2026-12-24
> Raw: [cupcat-readme](../../raw/content-tools/cupcat-readme.md)
> Updated: 2026-12-24

## Overview

CupCat (guigulaoshi/cupcat, MIT, JavaScript) is a **video studio for one creator that runs on your own computer**. You edit by talking to Claude Code, Codex or Antigravity, record with a teleprompter, stream to six platforms at once, and compare results on one page. It is a set of templates for [CatBox](../ai-coding-agents/catbox.md), by the same author.

It is very new: 71 stars at collection, created 2026-12-20. This page describes what the repo documents; nothing was installed or tested here.

The six platforms are Douyin, Bilibili, Xiaohongshu, WeChat Channels, YouTube and TikTok.

## The four parts

| Part | What it does |
|---|---|
| **CupCat** (parent) | Followers, views and likes per platform, a posting calendar, past streams, and the shared database |
| **Live** | Streams through OBS, with one feed for all comments and gifts |
| **Edit** | One chat per video: timeline editing, teleprompter recording, materials |
| **Script review** | Checks a script's opening, structure and evidence, and suggests a new order; it does not write the script |

## Editing by chat

- **You and the agent share one timeline.** Ask for "cut out the pauses, add subtitles", or drag clips yourself. Both change the same OpenTimelineIO (`.otio`) file, and the page locks while an agent command runs.
- **Source footage is never altered.** Cuts are timeline operations, and cleaned-up audio is kept as a version of the source.
- **The teleprompter doesn't scroll by itself.** You move it by hand.
- **Some features need extra local models.** Noise removal (DeepFilterNet3), voice separation, background removal and transcription are not installed by default. Without them the agent skips the step and tells you.
- **The editor runs without CatBox**, and has no third-party npm dependencies.

## Multistreaming

Comments and gifts from every platform land in one feed, and you can drag a comment onto the screen. Each platform is connected in one of two ways:

| Method | Default for | How it works |
|---|---|---|
| **Virtual camera** | Douyin, WeChat Channels | OBS feeds the platform's own streaming app, which sends the stream; CupCat only reads comments |
| **Stream key** | the others | You paste the key and CupCat relays the stream |

So "one studio window" still involves some setup per platform:

- Bilibili issues a new key for each stream.
- Xiaohongshu needs a 6-digit code from the phone app each time.
- TikTok gives a key only to eligible accounts, and its gifts are not read.

**Clips from streams.** After a stream, CupCat can transcribe the recording, split it by on-screen topic and suggest talking-head clips. The docs put a two-hour stream at about seven or eight minutes of processing.

## Stats and publishing

- **Stats** groups the same video across platforms into one row, so you can compare them side by side.
- **You make the final click on every platform.** The agent uploads, fills in the form and checks it, then stops before Publish or Schedule.
- **Publishing takes over your screen.** The agent works in your normal Chrome with real mouse and keyboard control, so you can't use the computer meanwhile.
- **Comment collection is read-only** and runs only when you ask.

Scheduling limits recorded in its publishing skill (check the live page, since platforms change them):

| Platform | How far ahead | Changing the time |
|---|---|---|
| Douyin | 2 hours to 14 days | edit in place |
| Xiaohongshu | 1 hour to 14 days | edit in place |
| Bilibili | 5 minutes to 15 days | edit in place |
| WeChat Channels | see the publishing page | upload the video again |
| TikTok | not stated | upload again, then delete the old post |

## Setup

- **macOS** for the full studio; on **Windows only the editor works**, standalone.
- Node.js 22.13+, Python 3 and CatBox.
- **Editing:** `ffmpeg`, plus Chrome or Edge.
- **Streaming:** OBS Studio with its WebSocket server on, the obs-shaderfilter plugin, `mediamtx` and `ffmpeg`.
- **Install** by telling your agent: "Install github.com/guigulaoshi/cupcat into my CatBox and open the video editor."

## Cautions

- **Prompt injection.** Live chat and comments are outside text that can mislead an agent. SECURITY.md suggests keeping "ask before each step" on if that worries you; CatBox agents act without asking by default.
- **Local storage has limits.** The README says footage, projects and logins stay on your computer, with no third-party studio server. Your chosen coding agent still receives what it reads, and videos go to the platforms you publish to.
- **Account risk.** The publishing skill avoids leaving automation traces in pages so that platforms don't throttle the account. That lowers the chance of detection; it does not make automation permitted, so check each platform's terms.

## Compared with

| | CupCat | [麦田 Maitian](maitian.md) | [AiToEarn](aitoearn.md) |
|---|---|---|---|
| Main job | edit, stream, then compare results | publish finished videos and track them | create, publish, engage and earn at scale |
| Editing and live streaming | both | neither documented | no live streaming documented |
| Final publish click | you, on every platform | you, on the four big Chinese platforms; X, YouTube and Instagram are automatic | automated |
| Data collection | comments only on request | daily | — |

Choose CupCat if you edit or stream on a Mac. Choose Maitian if your videos are already cut and you mainly want distribution and daily reports.

## See Also

- [CatBox](../ai-coding-agents/catbox.md): the workspace CupCat runs in
- [麦田 Maitian](maitian.md)
- [AiToEarn](aitoearn.md)
- [CreatorHub](creatorhub.md)
- [AI video creation tools compared](../ai-video-creation/ai-video-creation-tools-compared.md)
- [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md)

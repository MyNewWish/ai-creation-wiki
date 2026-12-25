# Popost: remake viral social videos and carousels as editable code

> Sources: PopostAI/popost README, LICENSE and skill, collected 2026-12-21; README update collected later; 开源星探 (WeChat), 5.7K Star！在 GitHub 上一上线就冲到了 Trending，让 AI Agent 复刻一切社媒爆款！, 2026-12-20
> Raw: [popost-readme](../../raw/ai-video-creation/popost-readme.md); [2026-12-20-popost-remake-viral-social-posts](../../raw/ai-video-creation/2026-12-20-popost-remake-viral-social-posts.md); [popost-readme-2026-12-24](../../raw/ai-video-creation/popost-readme-2026-12-24.md)
> Updated: 2026-12-25

## Overview

Popost is a skill plus CLI from CLIPCAT AI LTD. You give your coding agent (Codex, Claude Code, WorkBuddy and others) a link to a viral social video or image carousel, along with your topic and assets. The agent returns **an editable project, not a flat file**:

- for videos: the storyboard, motion, captions and timeline;
- for carousels: the cover, text hierarchy, layers and per-page layout.

You then swap the subject, product, copy or language and keep the structure. Popost bills itself as an open-source alternative to Higgsfield, Canva and CapCut. There is also a no-setup web app at popost.ai.

Stars: 1500+ on launch day and 5.7K at writing (per article); **10772 stars and 650 forks** on GitHub at the latest check, last push 2026-12-24. The WeChat article is promotional.

## How it works

- **"Post to code."** Every post becomes structured HTML plus a project configuration. A coding agent's usual skills (read code, change one part, iterate on versions) then carry over to social content. Changing the cat to a dog means editing a variable, not redrawing the image.
- **Two editors:**
  - a canvas editor for carousels: edit text, swap images, change fonts and colours, move layers, reorder pages; exports PNG, JPG, HTML and a project package;
  - a video Studio: view the video code, adjust captions and the timeline, or ask the agent to redo one segment; exports MP4 and **剪映/CapCut drafts** for finishing.
- **What stays editable.** Separate text, layers, captions and the timeline properties Popost exposes. Anything baked into pixels, such as a face or printed packaging, needs an asset edit or a regeneration.
- **Inputs.** Links from 14 platforms:
  - TikTok, Douyin, Xiaohongshu, Instagram, X, YouTube, Threads, LinkedIn, Reddit, Bilibili, Lemon8, Kuaishou, WeChat and Weibo;
  - `popost link platforms` gives the current list;
  - local videos, images and screenshots also work;
  - with no reference, you can start from 200+ templates.
- **Costs.** Popost itself is free. Image, video and TTS generation go through Popost-hosted models, your own API keys, or models your host agent already has. The motion-design and explainer examples need no video model at all. Presenter remakes do need one.
- **Requirements.** Node `^20.19` or `>=22.12`. Video production also needs FFmpeg and Chrome or Chromium. Install with `npm install -g popost && popost install`, which finds the agents on your machine.

## Changes in the 2026-12-24 README

- **Background auto-update.** A standard npm install now keeps itself up to date in the background: new patch and minor releases, checked against the registry before install, refreshing only the Skill copies that already exist. `popost update` runs it on request and `POPOST_NO_AUTO_UPDATE=1` turns it off. Turn it off if you pin tool versions, since a background update can change what your agent runs.
- **More agents detected.** The installer finds Codex, Claude Code, WorkBuddy, DSH, Gemini CLI, Cursor, OpenCode, Qwen Code, Kimi Code, Copilot CLI, Kiro, Trae, Qoder, Antigravity, Hermes and more ("20+ AI agents"). When it recognises none, it installs into the shared `~/.agents/skills` folder; `popost install --dir <skills directory>` handles agents that keep skills elsewhere.
- **Accounts are optional.** Local editing and export can work without a Popost account; an account is needed for hosted parsing, models, saved inspiration and cloud sync.
- **Licence:** unchanged. Apache 2.0 plus CLIPCAT AI LTD's additional terms, as in the table below.

## Example briefs (from the sources)

- Keep a reference video's glyph-and-line relay animation, but replace its English copy with a story about "five minutes" that turns into five hours.
- Turn an 11-page Instagram budget-travel list into a guide to slow travel in nine cities. Keep the headline hierarchy, the fixed info bar and the page rhythm, with all-new images and copy.
- Swap a jacket in a Douyin ad for your down coat using product photos you drag in. Keep the hook, the cuts and the caption style, with a Chinese voiceover, first 30 seconds only.

## Licence: not plain Apache

Popost is under Apache 2.0 **plus additional terms that take precedence**.

| Use | Permission |
|---|---|
| Running it, modifying it, using it for your own organisation (paid client work included) | free |
| Publishing a non-commercial fork under the same licence | free |
| Offering it to outside parties as hosted, managed or SaaS, or one installation with separate workspaces for two or more outside parties | **needs a commercial licence**, even if free |
| Selling it or bundling it in a product | **needs a commercial licence** |

- The Popost name and notices shown to users may not be removed.
- Outputs belong to you, commercial use included. You are responsible for having the rights to the reference material you remake.
- Contributors agree the licence terms may change.

**The rights question is the user's.** Remaking a viral post's structure, hook and motion is the point of the tool. The licence puts the copyright risk of the reference material on you.

## See Also

- [cinecode](cinecode.md): films written as one HTML file, rendered without a video model
- [huashu-art-motion](huashu-art-motion.md)
- [CreatorHub](../content-tools/creatorhub.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [AiToEarn](../content-tools/aitoearn.md): mass creation, scheduling and publishing across 14+ platforms
- [麦田 Maitian](../content-tools/maitian.md): publish the finished video to seven platforms and track results
- [Monid Free TikTok API](../content-tools/monid-free-tiktok-api.md): unofficial third-party API for public TikTok search, stats, comments and transcripts

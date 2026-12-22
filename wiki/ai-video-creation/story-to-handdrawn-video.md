# Story to Hand-drawn Video

> Sources: gnipbao, story-to-handdrawn-video GitHub README and repository metadata, collected 2026-12-10
> Raw: [story-to-handdrawn-video-readme](../../raw/ai-video-creation/story-to-handdrawn-video-readme.md)
> Updated: 2026-12-22

## Overview

story-to-handdrawn-video (gnipbao/story-to-handdrawn-video, MIT) is an agent skill plus a **Remotion renderer**. It turns Chinese story copy, or ordered images, into a 3:4 vertical, hand-drawn diary-comic animation. The output is a silent MP4 picture track, ready for voice-over to be added later. As of collection: 2605 stars; created 2026-07-21.

## How it works

- **Drawing.** The agent's own image tool draws each illustration together with accurate handwritten Chinese text.
- **Animation.** Text → black-and-white sketch → colour illustration, or a whole-page curl page-turn.
- **Style assets:** 327 in total, made up of 297 style recipes and 30 theme palettes, browsable in an online style library. It can also learn a style from a reference image and save it locally.
- **Agents:** Codex, Claude Code, Kimi Code and other skill-capable agents.
- **Requirements:** Node.js 20+, Python 3.10+, FFmpeg, and Chrome.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [huashu-art-motion](huashu-art-motion.md)
- [cs-board](cs-board.md)
- [cinecode](cinecode.md): agent skill that renders whole films from one code page, no video model
- [lemo-animi](lemo-animi.md): one-line stop-motion shorts; image sheets animated in code, no video model
- [Seven agent skills for explainer and motion video](seven-video-ai-skills.md): huashu, anatomy, sweety-handdraw, lemo-wake, simon-skills, vox-director, hand-drawn prompts

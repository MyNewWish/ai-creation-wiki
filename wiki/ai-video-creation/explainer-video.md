# explainer-video (doorlessai): 133 YouTube-explainer styles rendered in pure Three.js/Canvas code

> Sources: doorlessai/explainer-video GitHub README and repository metadata, collected 2026-12-27; 猫大人AI日记 (WeChat), "实测 3000 星开源代码视频工具：AI 自媒体场景下的能力边界与实操建议", 2026-12-18
> Raw: [explainer-video-readme-excerpt](../../raw/ai-video-creation/explainer-video-readme-excerpt.md); [2026-12-18-explainer-video-hands-on-limits](../../raw/ai-video-creation/2026-12-18-explainer-video-hands-on-limits.md)
> Updated: 2027-01-01

## Overview

**explainer-video** (doorlessai/explainer-video, MIT, 7021 stars at collection, created in December 2026) is an agent skill for Claude Code, Codex, Google Antigravity and Cursor. It turns one prompt into a finished **1080p MP4 with voice, captions and sound**. Every frame is drawn by code, so no AI video model is involved.

- **The templates.** It ships **133 deterministic `Three.js`, `WebGL` and `Canvas` templates** in 8 collections:
  - 100+ inspired by YouTube explainer channels (Vox, Kurzgesagt, Fern, 3Blue1Brown, Johnny Harris, LEMMiNO and more);
  - 33 for SaaS 3D launches, CLI demos and Shorts.
- **How it renders.** Headless Chromium renders the frames. FFmpeg mixes them with procedural Foley and free `edge-tts` narration. The README pitches this as **$0 in image or video API bills**.
- **QA.** An automated **`readcheck`** pass checks text bounds and collisions in both `16:9` (1920×1080) and `9:16` (1080×1920).

| Approach (README's table) | Text and data | Cost per video |
|---|---|---|
| AI video models (Sora / Runway / Kling) | Garbled text, invented numbers | $5 – $30 / video with retries |
| Remotion / Manim from scratch | Crisp | $0, but hours of scaffolding |
| explainer-video | Crisp, plus overlap QA | $0 API bills |

**Install:** `npx skills add doorlessai/explainer-video`. Alternatively, clone the repo, run `npm install`, and symlink `skills/explainer-video` into `~/.claude/skills/` or `~/.codex/skills/`.

**Example prompt:** a 25-second 16:9 film in the `wealth-scale-skyscraper` style, with narration, captions, Foley and -14 LUFS 1080p output.

## Hands-on (猫大人AI日记)

- **Speed.** A 24-second 3D scene rendered in under a minute. For example, `fern-3d-crime-room` is 1,204 lines of Three.js and rendered in 53.14 秒. `kurzgesagt-cosmos` is 983 lines of Canvas vector paths.
- **Sharp text and numbers,** with none of the drift seen in AI-generated video.
- **Multi-platform output.** One source gives landscape and portrait. Changing a word and re-rendering takes under a minute.
- **Pitfalls:**
  - Long Chinese sentences don't wrap automatically, so you must add line breaks by hand.
  - The default voice is weak, so connect your own TTS.
  - **In 9:16 the 3D model gets cropped, and `readcheck` still passes.**

**Verdict:** don't use it to replace Kling-class models for atmospheric B-roll storytelling. For **data charts and code demos** it's excellent as inserts. Wrap two or three templates into a fixed component library, then swap the copy and numbers each episode.

## Caveats

- **The channel styles are "inspired by" real channels.** For monetised channels, keep your own script, voice and topic, so the work doesn't read as a copy of a known channel's look. The README itself says YPP approval depends on your channel.
- **Sponsor and community links** in the README are promotional and are not covered here.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Free repos for a code-built film studio](free-repos-film-studio-list.md)
- [Seven agent skills for explainer video](seven-video-ai-skills.md)
- [cinecode](cinecode.md)
- [huashu-art-motion](huashu-art-motion.md)
- [CCTV-style voice mastering](../speech-and-voice/cctv-voice-mastering.md): a chain for the weak default voiceover
- [video-use](video-use.md): edits footage by reading word-level transcripts (~12KB) instead of frames, with a self-eval loop
- [raea](raea.md): agent-written TypeScript scenes rendered on your GPU for videos, ad versions, 3D and games; FSL licence (no competing products)

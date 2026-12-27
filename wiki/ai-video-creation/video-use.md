# video-use (browser-use): an agent skill that edits footage by reading transcripts, not watching frames

> Sources: browser-use/video-use GitHub README and repository metadata, collected 2026-12-27; AI深思智汇 (WeChat), "video-use 丢素材进文件夹，拿成片", 2026-10-16
> Raw: [video-use-readme](../../raw/ai-video-creation/video-use-readme.md); [2026-10-16-video-use-read-not-watch](../../raw/ai-video-creation/2026-10-16-video-use-read-not-watch.md)
> Updated: 2026-12-27

## Overview

**video-use** (browser-use/video-use, MIT, 32806 stars at collection) comes from the browser-use team. You drop raw footage in a folder, chat with Claude Code, Codex or another shell-capable agent, and get `final.mp4` back. It handles talking heads, montages, tutorials, travel footage and interviews, with **no presets or menus**. It is a skill for coding agents, not an editor you click through.

## The key idea: read the video

**The LLM never watches the video.**
- **Layer 1, always loaded.** One ElevenLabs Scribe call per source gives word-level timestamps, speaker diarization and audio events such as `(laughter)`. Every take packs into a single **~12KB** `takes_packed.md`.
- **Layer 2, on demand.** `timeline_view` renders a filmstrip with a waveform and word labels for a chosen time range. It's called only at decision points, such as ambiguous pauses, retake comparisons and cut-point checks.

The README compares this with dumping every frame: **45M tokens of noise** versus **12KB text plus a handful of PNGs**. It's the same idea as giving a browser agent a structured DOM instead of a screenshot.

## Pipeline

1. **Transcribe** the sources.
2. **Pack** the transcripts into one text view.
3. **Reason** about the edit. The agent proposes a strategy and **waits for your OK**.
4. **Write an EDL** (edit decision list).
5. **Render.**
6. **Self-evaluate.** It re-runs `timeline_view` on the rendered output at every cut, catching visual jumps, audio pops and hidden subtitles. If it finds a problem, it fixes the edit and re-renders, up to 3 times. You see the preview only after it passes.

What it does:
- cuts filler words and dead space;
- colour-grades automatically (or with any ffmpeg chain);
- adds **30ms audio fades** at every cut;
- burns in subtitles (2-word uppercase chunks by default);
- generates animation overlays through HyperFrames, Remotion, Manim or PIL, with one parallel sub-agent per animation.

Session memory persists in `project.md`, and all outputs go to `<videos_dir>/edit/`.

## Setup and caveats

- **Install.** Have the agent read `install.md`, or by hand: clone and symlink into `~/.claude/skills/`, then `uv sync` and `brew install ffmpeg`.
- **ffmpeg is required.** `yt-dlp` is optional.
- **Transcription needs your own ElevenLabs API key,** so it is not free to run and isn't fully local. Your footage's audio goes to ElevenLabs.
- **The README's design rule** is "12 hard rules, artistic freedom elsewhere".

## See Also

- [Six video plugins for DeepSeek Harness](deepseek-harness-video-plugins.md), which lists Video Use
- [Free repos for a code-built film studio](free-repos-film-studio-list.md)
- [explainer-video](explainer-video.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)

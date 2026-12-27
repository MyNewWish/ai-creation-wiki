# video-use 丢素材进文件夹，拿成片 (video-use: drop footage in a folder, get a finished cut)

> Source: https://mp.weixin.qq.com/s/jlm1kCf_L_SEEsENPlUs4w
> Collected: 2026-12-27
> Published: 2026-10-16 (WeChat account AI深思智汇; image post with caption)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption in English, keeping names and numbers. Images were not stored.

## Facts the wiki cites

- video-use (MIT, ★28,577 at the time) is from the browser-use team: hand editing to a coding agent, with no preset menus; talking heads, tutorials and travel footage all work.
- The counter-intuitive method: the LLM doesn't watch the video, it reads it. Footage is transcribed with word-level timestamps and packed into about 12KB of text as the main view; visual composites are generated only on demand. The README contrasts 45M tokens for the brute-force approach with 12KB text plus a few images.
- Six-step pipeline: transcribe, pack, reason, EDL, render, self-evaluate. Self-evaluation re-runs the visual composite at every cut of the rendered result, catching visual jumps, audio pops and hidden subtitles; you see the preview only after it passes, with up to three fix-and-re-render rounds.
- Jobs: cut filler words and silence, auto colour grading, 30ms audio fades at cuts, burned subtitles, animation overlays (Remotion / Manim etc., parallel sub-agents). Memory is written to project.md.
- Caveats: transcription depends on ElevenLabs and needs your own key; ffmpeg is a hard dependency; manual macOS install uses brew. It is a skill for coding agents, not an editor for people to click.

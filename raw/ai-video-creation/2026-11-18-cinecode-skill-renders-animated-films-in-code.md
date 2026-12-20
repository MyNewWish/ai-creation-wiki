# 又一个神级 Skill：不靠视频模型，一句话让 AI 靠代码渲染出一部动画片

> Source: https://mp.weixin.qq.com/s/zC0Nvrh7tDMlLWtc1iSM9Q (WeChat article by AI开源无界)
> Collected: 2026-12-20
> Published: 2026-11-18

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim.

## Facts

- cinecode (sarpstar/cinecode): open for just over two weeks, with 2600 多 stars and 400 多 forks at writing. A skill for coding agents: Claude Code, Cursor, Codex, Antigravity. It calls no video model; the agent writes the script, renders frames in code, does sound, and hands over an MP4. Covers short films, long YouTube videos, ads, vertical explainers, MVs.
- Official 30-second showreel: woodcut-style snowscapes, a paper city in code rain; no frame from a video model, all rendered by code in headless Chrome.
- Films under three minutes are one self-contained film.html; scenes are functions of time in Canvas 2D or three.js; headless Chrome renders frame by frame; sound via Web Audio; ffmpeg muxes to MP4.
- Benefits: each frame a pure function of time, re-render identical (no "gacha"); change a shot's code and other shots are untouched; no model cost for picture — tokens only for script and code. You get the full source as well as the MP4.
- Quick mode (under three minutes): a few questions (medium, length, landscape or portrait, narration), then a text plan (second-by-second beat table + director card), then stills of two scenes (the opening and the one most different), low-res draft, up to two revision rounds, final; about 3 approvals. Film mode for ten minutes and longer: interview, script, animatic step by step, 6 到 8 approvals.
- Author's example: a seven-word prompt for a 45-second Matrix tribute; he only picked among proposals and gave one revision note. He says a video model would cost more and might not satisfy.
- The writer's own test in Codex: one sentence asking for a 30-second Tom-and-Jerry-style chase; chose cartoon sound effects only, no music; it generated characters and storyboard, asked to confirm style, delivered a 30-second MP4. The characters are the AI's own interpretation, not the original animation.
- Ideas are crossed with a random real-world thing (museum piece, animal, space photo). Eight style presets: cinematic realism, anime cel, pastel picture book, claymation, papercut collage, retro VHS, glossy commercial, hand-drawn ink.
- Narration can be set to come through a medium (close to the ear, tape, radio) and a space. MVs: measures the song's beat grid, cuts on bar lines, one picture per lyric line.
- Requirements: Node.js 22 以上, Python 3.9 以上, ffmpeg, Chrome, and a GPU Chrome can use; rendering and mixing run offline once installed.
- The guard hook (stops the agent going ahead before you approve the script) works only in Claude Code, not Codex; workaround: tell Codex up front to wait for approval before long steps.
- View: not a replacement for video models on realism, portraits or physical texture; its strengths are editability, stability and batch work — product films, fixed account columns, science explainers. "Save format" keeps a film's style, fonts, sound and rhythm for the next episode.
- A user's one-line "make a self-introduction ad" produced a film of over a minute drawn as a hand-drawn set-plan with cameras, cranes and tracks labelled.

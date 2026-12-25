# MotionHarness

> Sources: 土著哥聊AI (WeChat), "MotionHarness：专为 Agent 打造的视频动效精修工作台", 2026-11-18
> Raw: [2026-11-18-motionharness-agent-motion-graphics-workbench](../../raw/ai-video-creation/2026-11-18-motionharness-agent-motion-graphics-workbench.md)
> Updated: 2026-12-25

## Overview

MotionHarness (motionharness.top) is a **motion-graphics workbench for AI coding agents**. The agent writes the animation as code. MotionHarness supplies the rest of the "film set" in a browser Studio:
- preview and a timeline
- click-to-mark change requests
- version history
- export and packaging

You act as director. Instead of re-rolling a generated clip until the title colour is right, you point at the frame and the agent edits only that part of the code.

The article positions it against three alternatives:
- **AI video generation** creates from nothing but edits imprecisely.
- **After Effects** gives fine control but has a high barrier.
- **Remotion** renders video from code, but you build the whole project yourself.

MotionHarness also claims to save tokens, because the agent no longer rewrites preview, timeline and export scaffolding every session. It is at version 0.1.x. Its author says on Weibo it is currently completely free, and the site has no pricing page.

## How it works

- **Standard projects** have two core files: `mh.json` for canvas size, duration and frame rate, and `src/scene.js` for the visuals. Any web tech works (HTML, CSS, JS, Canvas, SVG, Three.js), so there is no private animation API to learn.
- **Pro projects** store code, parameters and assets separately. Hand-tuned parameters are never written back into source, so the agent's next code edit can't wipe them. Pro adds layers, keyframes, curves and template controls, and needs pnpm 10+. The PRO button in Studio generates a prompt that has the agent split the scene into layers and parameters. The original Standard project is kept.
- **Agent skill.** Start prompts with "先读 mh skill" (read the mh skill first). It teaches the agent the project layout, the time contract and the export commands.
- **Markers.**
  - Click a point on the frame and type a change. The marker records the time, the screen coordinates and an automatic screenshot, so "this one here" is unambiguous.
  - Claude Code, Codex and Kimi Code have official hooks that attach pending markers to the next message automatically. With Trae or other agents, you copy the marker prompt across by hand.
- **Versions.** Every round of agent edits lands in one history you can compare and undo.

## Setup and export

- **Requirements:** Node.js 22.15+, Chrome, and an agent that can run local commands. No admin rights or login are needed.
- **Install and open:** `npm install -g @motionharness/cli`, then `mh doctor`, `mh new ./my-motion` and `mh open ./my-motion --browser`.
- **Windows snags:** the npm global folder may be missing from PATH, and PowerShell may block `mh.ps1`. Use cmd or `mh.cmd` instead.
- **Export formats:** MP4, HEVC, ProRes, GIF, WebP, a PNG sequence, or WAV audio alone. Preview and export share one timeline. From the CLI, use `mh render motion.mp4 --project ./my-motion`.
- **Handoff:** `mh pack` bundles source, config and assets into a `.vmg` file, and `mh unpack` restores it. The author's package was 7 files and 23KB, and passed the integrity check.
- **DaVinci Resolve bridge:** macOS only.

## The author's test

The author has no After Effects or React experience. They built a "周末计划" (weekend plan) intro in Standard mode with a prompt that told the agent to read the mh skill first, make a 5-second dark intro, then open Studio. The agent chose plain DOM + CSS.

One marker at 2 s asked for an orange title and a subtitle 0.3 s later. The agent changed `src/scene.js` and nothing else.

The export was an MP4 (H.264) at 1280×720, 30 fps: 5 s, 150 frames, 413KB. The article calls the piece a 12-second intro in places, but its prompt and export both say 5 seconds.

The author's habits for less rework:
- one change per marker
- speak in times and positions (e.g. 「标题在 1.2 秒从下方弹入，停留 2 秒」), not vague requests to make it look classier
- save a version before big edits

## Fit and limits

- **Good for:** intros, lower thirds, data animation, product demos and talking-head packaging, i.e. graphics plus timing.
- **Not for:** complex 3D characters, live footage or long-form editing.
- **Not one-click.** You need a terminal, npm and some practice directing agents. The docs are mostly in English.

## See Also

- [Free repos for a code-built film studio](free-repos-film-studio-list.md), the Remotion / HyperFrames code-as-camera route
- [huashu-art-motion](huashu-art-motion.md), agent-drawn art-style animation
- [OpenMontage](openmontage.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [cinecode](cinecode.md): agent skill that renders whole films from one code page, no video model
- [Cinetic](cinetic.md): MIT motion-design skill/plugin; agent turns a brief into a launch film with music, plus the editable code

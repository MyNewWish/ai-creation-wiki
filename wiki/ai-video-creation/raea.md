# raea (Render Anything Engine): your agent writes TypeScript scenes, your GPU renders video, ads, 3D and games

> Sources: shinyobjectz/raea GitHub README, LICENSE and metadata, collected 2027-01-01; 未晚x先生 (WeChat), "9701星了：raea让AI写代码做视频、3D和游戏，本地GPU渲染，免费不用账号", 2027-01-01 (read-only review; not installed or run)
> Raw: [raea-readme-excerpt](../../raw/ai-video-creation/raea-readme-excerpt.md)
> Updated: 2027-01-01

## Overview

**raea** (shinyobjectz/raea, 10188 stars at collection, growing by about 1500 a day at the end of December) makes **videos, ads, motion graphics and games on your own computer**. Your AI agent writes the scene as **TypeScript with Solid and Three.js**, and raea renders it **on your GPU, without a browser**. It's free and needs no account. A bundled skill teaches Claude Code, Codex and similar agents how to use it, and there's an MCP server (`claude mcp add raea -- raea mcp`).

You ask in plain words, for example: *"Cut these clips into a 15-second ad with captions. Try three openings, in 9:16 and 1:1."*

## What it's built for

- **Ad campaigns with many versions.** Openings, offers, lengths and sizes share one cut, so one change reaches every version. raea renders each shared part once: a test campaign needed only 2,062 of its 12,084 frames drawn. The vendor's benchmark, on an M5 Pro, gives **12 ads in 36.5 seconds against 12 分 08 秒 for Remotion**. These are its own numbers, and its benchmark page says where reuse won't help.
- **`raea serve`**, a review page in the browser:
  - **cut by the words:** it knows who says what, so the agent picks lines instead of timecodes, and captions follow;
  - **comment on the picture**, and the agent answers what changed;
  - see every version in one place.
- **Other outputs from the same scene file:**
  - `raea page` builds a website that plays the scene;
  - `raea play` runs it as a **playable game** in a window;
  - `--all` renders every version and size.
- **Optional ray tracing** in Slang, for soft shadows and reflections. Render a single frame (`--at 0:00`) first, because it's slower.
- **Tables as input.** Scenes can read text, prices and sizes from a table, so one file makes them all. Approving, sharing and sending stay with a person.

## Versions and caveats

- **0.3 is a full rewrite,** in Solid, not React. It's smaller and faster: the Mac download is 70 MB instead of 328, and a 10-second ad takes 2.1 s instead of 5.3 s. But **it can't open 0.2 projects.** Several features exist only in 0.2: the desktop app, the drag-and-drop timeline, moving 3D parts by hand, and Bevy and Blender plugins. Many online tutorials still describe 0.2.
- **Install by piping a script into your shell** (`curl … | sh` on Mac and Linux, `irm … | iex` on Windows). The reviewer's advice is the right habit: **download the script and read it first**, and have your agent report what it downloads and writes before running it. Linux also needs `ffmpeg libasound2t64 libpipewire-0.3-0`.
- **Stability:** reports say Linux and Windows are still rough, and 0.3 is brand new. Try small scenes before betting a real project on it.
- **Licence: FSL-1.1-ALv2, not open source.** You can use, modify and share it for anything **except a competing product**, and each version becomes Apache 2.0 two years after release. GitHub shows the licence as "Other"; go by the LICENSE file.

## A good first test

Have your agent:
1. verify the repo and licence;
2. read the install script;
3. install it and report the version;
4. write a few-second scene;
5. render an MP4;
6. grab one PNG frame to check the picture isn't black;
7. open a tiny game with `raea play`.

If all three outputs work, grow from there.

## How it compares in this wiki

- [Remotion and HyperFrames](ai-motion-studio.md) are the usual code-video engines. raea's pitch is GPU rendering with no browser in the loop, and shared versions.
- [Ashen](../ai-3d-and-motion/ashen-engine.md) is the same "scene is code" idea for cinematic 3D on Windows.
- [cpp-motion-guide](five-free-tools-without-video-models.md) uses code for previz before paid video.
- [OpenDirector](opendirector.md) is a timeline for generated footage.

## See Also

- [AI Motion Studio](ai-motion-studio.md)
- [Ashen](../ai-3d-and-motion/ashen-engine.md)
- [OpenDirector](opendirector.md)
- [Five free tools that save video-model credits](five-free-tools-without-video-models.md)
- [Explainer Video](explainer-video.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)

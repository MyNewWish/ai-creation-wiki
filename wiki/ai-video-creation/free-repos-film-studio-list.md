# Free repos for a code-built film studio (张林不跟风 and 明见如是 lists)

> Sources: 张林不跟风 (WeChat), "13个免费仓库，做成电影工作室", 2026-11-27; 明见如是 (WeChat), "做 AI 视频的，这 15 个 GitHub 仓库真是挖到宝了！", 2026-11-21; AI拾荒者Alina (WeChat), "最近爆火的 AI 代码视频，都出自这 8 个仓", 2026-10-22; AI赛博搬砖工 (WeChat), "13个开源库喂给Codex，视频才满血", 2026-12-23
> Raw: [2026-11-27-13-free-repos-film-studio](../../raw/ai-video-creation/2026-11-27-13-free-repos-film-studio.md); [2026-11-21-15-github-repos-for-ai-video](../../raw/ai-video-creation/2026-11-21-15-github-repos-for-ai-video.md); [2026-10-22-eight-repos-behind-code-videos](../../raw/ai-video-creation/2026-10-22-eight-repos-behind-code-videos.md); [2026-12-23-13-open-source-libs-for-codex-video](../../raw/ai-video-creation/2026-12-23-13-open-source-libs-for-codex-video.md)
> Updated: 2026-12-31

## Overview

Two WeChat accounts posted near-identical lists of free GitHub repositories that together act as a "film studio": an agent writes code, and the code renders video.

- **张林不跟风 (late November)** posted a picture post of 13 items, one line each, with no links ("仓库名直接在 GitHub 搜就能找到"). Only its text was collected.
- **明见如是 (November)**, published six days earlier, lists 15 repos with GitHub links and star counts. It orders them by the stages of making one film, from "understanding" to "shipping". The author checked the stars themselves and warns that they keep changing and are a reference, not a conclusion.

The lists share 12 items. 张林不跟风 adds FFmpeg; 明见如是 adds Unslop, Impeccable and Anthropic Skills. 明见如是's advice is to install only the stage you are stuck on, not all 15. Both authors say plainly that not every item is a Claude Code skill: some are prompt collections, some are animation libraries, and some are apps or command-line tools.

## The list, by stage (明见如是 order)

| Stage | Item | Repo | 明见如是 stars | What it does | In this wiki |
|---|---|---|---|---|---|
| 1 Understand | Rea-Video | JuneYaooo/rea-video | 一万一千多 | breaks a reference mp4 down shot by shot | — |
| 2 Style and prompts | Lemo-Opuscar | lemomo-ai/lemo-opuscar | 一万八千多 | 99 film styles in 15 groups, each with a code-built short and a `STYLE.md` | — |
| 2 Style and prompts | Awesome Opus 5.5 Videos | yihui-dev/awesome-opus5-5-videos | 一千六百多 | 703 prompts (明见如是: "七百多条") for code-made videos, each with the original author's text | — |
| 3 Code as camera | Remotion | remotion-dev/remotion | 七万多 | video in React | used by [OpenMontage](openmontage.md), [Story to Hand-drawn Video](story-to-handdrawn-video.md) |
| 3 Code as camera | HyperFrames | heygen-com/hyperframes | 八万多 | HeyGen's; write HTML, render to MP4, built for agents (写 HTML，渲视频，为 Agent 而生) | used by [OpenMontage](openmontage.md), [OpenGame](../ai-game-creation/opengame.md) |
| 3 Code as camera | Remotion Skills | remotion-dev/skills | 七千多 | official agent rules for Remotion | — |
| 4 Effects and 3D | EffectCraft | storytold/effectcraft | 八千九百 | Rust compositor | — |
| 4 Effects and 3D | PixelFX | patch-gg/pixelfx | 八千三百 | 244 pixel-art effects as code | [pixelfx](../ai-game-creation/pixelfx.md) |
| 4 Effects and 3D | Three.js | mrdoob/three.js | 十一万多 | browser 3D | e.g. [Three.js Game Skills](../ai-game-creation/threejs-game-skills.md) |
| 4 Effects and 3D | GSAP | greensock/GSAP | 三万多 | web animation library, now fully free | HyperFrames stack in [OpenMontage](openmontage.md) |
| 4 Effects and 3D | [Blender MCP](../ai-3d-and-motion/mcp-for-blender.md) | ahujasid/mcp-for-blender | 三万多 | community (not official) MCP bridge to Blender | bridge used by [Blender Skills](../ai-3d-and-motion/blender-skills.md) |
| 4 Effects and 3D | ComfyUI | Comfy-Org/ComfyUI | 十四万多 | node-based diffusion front end for footage, background swaps and frame interpolation | used by [IV Studio](iv-studio.md), [FreeVideo](freevideo.md), [Openfield](openfield.md) |
| 5 Remove the AI look | Unslop | heydamir/unslop | 一万八千多 | skill that finds and fixes "slop" in pages | — |
| 5 Remove the AI look | Impeccable | pbakaus/impeccable | 十一万多 | design vocabulary and AI-look rules for agents | — |
| 5 Remove the AI look | Anthropic Skills | anthropics/skills | 十九万多 | official skills repo that most of these skills grow from | — |
| (张林不跟风 only) | FFmpeg | — | — | command-line export, transcoding, cutting | used by many tools, e.g. [OpenMontage](openmontage.md) |

## Details from 明见如是

- **Rea-Video.** You give it an mp4. It labels each shot as live-action, AI-generated or rendered from code, and works out camera count, lighting and props. It writes two outputs: `report.html` for people, and a layered `VIDEO.md` that an agent reads one layer at a time to save tokens. It needs ffmpeg and Python 3.10+.
- **Lemo-Opuscar.** After one install, a single line asks it to shoot your own subject in a chosen style. Its author says it works well with Claude-family models at high effort, and other models may not reproduce the styles.
- **Remotion or HyperFrames.**
  - *Remotion* suits reusable components and data-driven animation: change a title component once and thirty videos update.
  - *HyperFrames* is the shortest path for product demos, UI motion and dashboards that an agent writes in one go.
  - *Remotion Skills* collects the Remotion patterns that break and installs with `npx remotion skills add`. The author says it noticeably cuts rework.
- **EffectCraft.** Compositing, layers, keyframes, 300-plus effects, and a 3D camera and lights. It runs natively on macOS, Windows and Linux, and in the browser. The author takes its "young" self-description at face value, with open issues numbering 一千多.
- **PixelFX.** Character effects come as full move sets (charge, release, contact freeze, recovery) that chain into combos and export as sprite sheets.
- **Blender MCP.** The install takes three steps: pip install, the Blender add-on, and starting the MCP server and registering it in the client. Missing any one breaks the connection.
- **Unslop.** It hunts the model's default taste: purple gradients, glowing borders, emoji used as icons, shouty copy and uneven spacing. It then iterates toward your product's direction. It understands Next.js, React, Vue, Svelte and Tailwind, and can work from just a live URL.
- **Impeccable.** It gives four verbs (polish, bolder, critique, audit) plus 62 hard rules that catch the AI look with no model calls and no API key. Unslop edits pages; Impeccable supplies the vocabulary and the checks.

## Two more lists

### The 8 repos behind viral AI code videos (AI拾荒者Alina, October 2026)

This post explains the method behind the "code videos". **No video model is used, and no frame is AI-generated.** The model writes HTML, Canvas and Three.js. A headless browser exports the frames one by one, and FFmpeg assembles them. Even the music and sound effects are written in code. The payoff is control, reusable styles, and re-rendering by changing one line of the prompt instead of re-rolling.

Only five of the eight repos are named in the readable caption. GitHub figures below were collected for this wiki on 2026-12-27 by name match:

| Repo | What the post says | GitHub (name match) |
|---|---|---|
| awesome-opus5-5-videos | Biggest collection of viral examples, each with its prompt | yihui-dev, MIT, 18215 stars |
| lemo-opuscar | Closest to out-of-the-box: install the skill, pick one of 51 styles (later grew to 99, see above) | lemomo-ai, licence NOASSERTION, 33821 stars |
| pdoom-video | Full source of a lyric music video; renders locally at 4K60 | mexicat/pdoom-video, MIT, 4238 stars |
| mg-styles-15 | 15 motion-graphics styles, including the music and sound-effect synthesis code | Vincentwei1021/mg-styles-15, MIT, 5122 stars |
| opus-video-prompts | 18 Chinese prompts to paste into Claude Code | joeseesun/opus-video-prompts, no licence detected, 1476 stars |

Its conclusion is that the barrier is no longer technical. What remains is **choosing topics and taste**.

### 13 open-source libraries to feed Codex (AI赛博搬砖工, December 2026)

This post's thesis is to **use the model as a dispatcher**. The model writes code, calls tools and chains the steps, while open-source libraries do the images, camera, editing and sound. Feed each library's repository to Codex, then call them by stage:

| Stage | Libraries |
|---|---|
| Code to video | HyperFrames (HTML/CSS/animation to MP4), Manim (explainer animation), MoviePy (Python cutting and titles) |
| 3D and VFX | ComfyUI, Three.js, Blender MCP ([MCP for Blender](../ai-3d-and-motion/mcp-for-blender.md)), Wan2.2 (Alibaba's open text/image-to-video model) |
| Editing | OpenCut, FFmpeg, LosslessCut |
| Voice and music | Fish Speech (TTS and cloning), Chatterbox (emotion control; the post says it has been unmaintained since 2026 年 8 月, kept as an MIT archive), AudioCraft (MusicGen, AudioGen) |

**Licence warnings from the post.** These were not checked here.
- **Fish Speech:** a community licence, free for commercial use under 50 万美元 annual revenue. Hosted services are excluded, and the S2-Pro weights are research-only.
- **AudioCraft:** the code is MIT, but the model weights are **CC-BY-NC 4.0, non-commercial only**.

**First step it recommends:** find the weakest stage of your video and pick 1 to 2 libraries for it. Have Codex install them and render a sample of about 5 seconds, then decide whether to add the next library.

## Caveats both posts raise

- **Setup is the real cost.** ffmpeg, Python 3.10, Node, Blender and ComfyUI each have dependencies, and local models need a GPU.
- **Rendering video from code is slow.** At higher resolution and longer length, renders take hours.
- **Prompt licences.** The videos in the prompt libraries are other people's work, so check the original licence before any commercial use.
- **Not verified here.** Rea-Video, Lemo-Opuscar, Awesome Opus 5.5 Videos, EffectCraft, Remotion Skills, Unslop and Impeccable have no README in this wiki. Their counts, claims and licences come only from these posts, and "free" was not checked against each licence. Star counts are the authors' snapshots. For example, the pixelfx README collected later for this wiki showed more stars than 明见如是's 八千三百.

## Takeaways

- **It's a code-first pipeline.** Most items turn code or HTML into frames (Remotion, HyperFrames, GSAP, Three.js, PixelFX). Only ComfyUI is a generative-model runner. This matches the wiki's agent-orchestrated tools such as [OpenMontage](openmontage.md), which combine the same pieces.
- **Taste tools are a new stage.** 明见如是 adds a closing stage (Unslop, Impeccable) aimed at the "AI look" of the finished output. The author calls it the stage most worth installing.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [huashu-art-motion](huashu-art-motion.md)
- [cpp-3d-styles](cpp-3d-styles.md): 630 code-built 3D animation styles in C++
- [AI 3D and motion tools compared](../ai-3d-and-motion/ai-3d-and-motion-tools-compared.md)
- [MotionHarness](motionharness.md), an agent workbench for editing code-built motion graphics
- [Astra 3D Studio and a 20-repo open 3D studio stack](../ai-3d-and-motion/astra-3d-studio-and-20-tool-stack.md): the 3D-studio counterpart list
- [cinecode](cinecode.md): agent skill that renders whole films from one code page, no video model
- [Bloodshot (Anomaly)](bloodshot.md): MIT code-first film studio (3D, simulation, editing, sound) built for coding agents
- [explainer-video](explainer-video.md): 133 YouTube-explainer styles in pure Three.js/Canvas, with readcheck QA
- [video-use](video-use.md): edits footage by reading word-level transcripts (~12KB) instead of frames, with a self-eval loop
- [AI Motion Studio](ai-motion-studio.md): routing rules, 6 skills and a profile installer over 38 open-source video, 3D and audio tools for coding agents

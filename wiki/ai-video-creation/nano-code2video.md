# NVIDIA nanolize and nano-code2video: lean code-built 3D films from a brief (Blender, Three.js, GLSL, C++)

> Sources: NVlabs/nanolize README and nano-code2video SKILL.md, nanolize/code2video-nano README, collected 2026-12-25; 宥歆的AI研究笔记 (WeChat), "英伟达开源了一套专门教AI制作3D视频的Skill", 2026-12-24; 极客之家 (WeChat), "英伟达放大招，一个 Skill 让 Agent 拍出电影级 3D 视频", 2026-12-27; Vision科技 (WeChat), "英伟达开源了一种新的AI拍电影方式", 2026-12-27
> Raw: [nanolize-code2video-readme](../../raw/ai-video-creation/nanolize-code2video-readme.md); [2026-12-24-nvidia-nano-code2video-skill](../../raw/ai-video-creation/2026-12-24-nvidia-nano-code2video-skill.md); [2026-12-27-nano-code2video-cinematic-3d-skill](../../raw/ai-video-creation/2026-12-27-nano-code2video-cinematic-3d-skill.md); [2026-12-27-nanolize-apollo-11-3d-scene-film](../../raw/ai-video-creation/2026-12-27-nanolize-apollo-11-3d-scene-film.md)
> Updated: 2026-12-27

## Overview

**nanolize** (NVlabs/nanolize, **Apache-2.0**) is NVIDIA Labs' "Start nano. Stay nano." project. It teaches coding agents to write **lean code**, and for video, to turn a written brief into a film made entirely of code. It has three parts:

| Part | What it does |
|---|---|
| **nano-code2video skill** | one agent writes code that builds 3D scenes, animates cameras and syncs sound |
| **nano-code2video harness** | many agents build Blender scenes, compare shots and render the film on a Linux Slurm GPU cluster |
| **nano-coding skill + nanolize CLI/plugin** | general lean-code skill, plus a tool that rewrites an existing repo smaller and verifies chosen behaviours are preserved |

**Status at collection:** 3008 stars (3995 at a later check), 219 forks, created 2026-12-04, last push 2026-12-25. There's a technical report on arXiv. Supported clients are Claude Code, Codex, Cursor and Gemini / Antigravity.

**Why it matters compared with video models:** as with [CineCode](cinecode.md) and [Cinetic](cinetic.md), you get **the source as well as the MP4**. Unlike output from Seedance or Kling, you can change the camera, switch day to night, or swap a product's colour, background or logo, then re-render, and keep every version in Git. The WeChat post pitches this for paid ad, product-film and 3D animation work.

## The skill: lean code, same quality

`nano-code2video` optimises for **the fewest code tokens that still render exactly the declared video, in few agent turns**. It never lowers visual or audio quality or cuts the brief to get there. Its main rules:
- **Load only what the stack needs.** Read only the reference file for your stack: Python 2D/Manim, moderngl + GLSL, Blender (`bpy`), Three.js / Canvas, or pure C++17 + ffmpeg. Add `audio.md` if the film needs procedural sound.
- **Hard-code the spec.** Width, height, FPS, duration and sample rate are module-level literals, with exact frame and sample counts computed from them.
- **Keep the deliverable small and flat.** One to four files, and anything `render.sh` doesn't read doesn't exist in the repo.
- **One shot table drives the film.** Acts, shots, camera moves, palettes, captions and audio cues live in one table driven by one loop, never duplicated per act.
- **Shared helpers first.** Easing, camera and shader helpers are defined up front, and a helper is extracted on the **second** repetition.
- **Size calibration:** a 24–60 s single-stack piece usually lands around 150–600 lines. Complex 3D or longer films grow with their content.

**The measured effect:** across 23 side-by-side procedural-video comparisons, runs with the skill averaged **51.4% smaller code, 68.7% fewer session tokens and 53.2% lower cost** than runs without it. These are NVIDIA's own figures. The case repo **nanolize/code2video-nano** has the briefs and rendering source for 21 projects: a black hole, a Dyson sphere, a space elevator, a storm lighthouse, a mech arena, a cyberpunk "Cyber Harbor Bridge" and more. Each of the 23 comparisons has a `no-skill/` and a `with-skill/` version, 46 in total, so you can **diff the code before and after the skill**. That repo shows no licence, so study it but don't reuse it without asking.

**Install:** copy `nano-skill/SKILL.md` into your agent's skills folder as `nano-coding`, and `nano-code2video/skill/` (including `references/` and `assets/`) as `nano-code2video`. Neither needs a daemon.

## The harness: a multi-agent film studio on a cluster

The harness runs a whole production. Agents build and review Blender scenes, render on a Slurm cluster and check the finished film.
- **Requirements:** Linux, Blender 4.5 LTS, FFmpeg and bubblewrap.
- **Test for free first:** a CPU smoke test uses stand-in agents and no model logins.
- **The real example costs money.** The full minimal example, a marble rolling across a desk into a book, needs **one node with four CUDA GPUs** plus paid Codex and Claude Code sessions. The `supply` command is the step that starts spending.

The README's production table shows what full films cost:

| Film | Length | Agent sessions | Tokens (M) | Model cost | GPU hours |
|---|---|---|---|---|---|
| Apollo 11 | 232s | 14,271 | 23,381 | $14,660.39 | 500.43 |
| Rally in the Rain | 40s | 515 | 6,281 | $4,518.60 | 731.30 |
| Space Elevator | 28s | 1,103 | 1,833 | $1,211.43 | 39.44 |
| Nano Interstellar | 30s | 761 | 1,039 | $703.72 | 25.40 |
| The Watchmaker | 15s | 181 | 548 | $358.44 | 25.08 |

**Apollo 11 wasn't one-click.** A second post on the same release notes that the 3 分 52 秒 film still needed **manual assembly and polishing** between agent runs, and that GPU charges come on top of the model bill.

A cheaper example: **The Last Bowl**, 30 seconds of a steaming bowl of wontons, cost 691 美元.

**Rally in the Rain** recreates the rally demo OpenAI showed with GPT-Ada, a model that hasn't been released. 515 agents ran for 33 hours, building the whole car in Blender from the chassis up, with simulated tyre physics and wipers clearing mud from the windscreen. The comparison with GPT-Ada's demo is the authors' own claim; the original is on the project page for you to judge.

Model cost uses historical rates and excludes GPU charges. **Read it as a ceiling, not a recipe.** A fully autonomous multi-agent film can run into thousands of dollars. The single-agent skill is the practical entry point.

## Benchmark: what a 10-second clip costs

A later article cites NVIDIA's benchmark page. It covers four briefs (a pocket-watch close-up, a six-axis robot arm, a forklift follow shot and a steam train at dawn) and **17 full runs**, each 10 s at 960×540 with sound.
- **Reliability:** 15 of the 17 ran with **no human intervention**. One failed, and one needed a person to step in.
- **Time and tokens:** each completed clip averaged **two hours** and 1.8 亿 Codex input tokens, about 1800 万 tokens per second of 540p video. 98% were **cache hits**, so the real bill is much lower than the raw count suggests.
- **Rendering:** under one H100 GPU hour per clip.

**Limits:** NVIDIA's own limitations document reports **126 photorealism checks, none passed**. The output looks clearly 3D-rendered. It suits product demos, explainer animation and title sequences, not live-action drama. At two hours per 10-second clip, it's a workflow for editable, versioned films, not fast commercial output.

## nanolize for existing repos

Beyond video, the `nanolize` CLI and Claude Code / Codex plugin rewrite an existing repository leaner. It works in an isolated worktree, leaves your branch untouched and verifies the behaviours you chose to keep. With `product=video` it checks that the rendered video matches visually and the audio is bit-identical. NVIDIA reports 23 repositories rewritten across seven languages (including requests, click and tqdm, passing all 1318 behaviour checks), averaging 45.3% fewer tokens on 9 Python benchmarks.

## Practical path

The WeChat post's advice, which matches the README:
1. Install the two skills.
2. **Reproduce a published case first,** such as Cyber Harbor Bridge (Three.js), with render-and-screenshot feedback.
3. Compare runs with and without the skill on the same model and prompt.
4. Only then make your own film.

Don't trade quality for fewer tokens, and don't let the agent call paid services without asking.

## See Also

- [CineCode](cinecode.md)
- [Cinetic](cinetic.md)
- [C++ 3D styles](cpp-3d-styles.md)
- [Blender Skills](../ai-3d-and-motion/blender-skills.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Bloodshot (Anomaly)](bloodshot.md): code-first film studio in one language; each film is a deterministic ~5 MB binary

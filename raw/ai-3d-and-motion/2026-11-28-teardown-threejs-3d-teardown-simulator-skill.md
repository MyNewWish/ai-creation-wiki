# AI 王炸！three.js 开源 3D 拆解模拟器 Skill，一句话让 WorkBuddy 生成 3D 实景教学程序

> Source: https://mp.weixin.qq.com/s/FTfFbttSq3JuN-pWVGeyzQ (WeChat article by IoT物联网技术)
> Collected: 2026-12-14
> Published: 2026-11-28

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English. Read the original at the source link above.

## Facts

- teardown (elvarofficial/teardown, MIT): agent skill that builds 3D machine teardown simulators from one sentence (demoed in WorkBuddy).
- Output: one offline HTML file, three.js rendering, no third-party services; sound made procedurally in Python; optional 60fps MP4 with sound via FFmpeg.
- Simulator: model built in code (casing, parts, moving parts); preset mechanical motion (joints, gears, pistons); live gauges (speed, pressure, angle); a button per part to hide, expand or detach; orbit, cross-sections, transparency; auto guided tour when idle.
- Repo: `SKILL.md` (code modelling, real dimensions, disassembly, visual review); toolkit (one HTML with three.js + fonts; Playwright frames to 60 fps video; Python stdlib audio); examples: V8, Cessna 337 landing gear, Theo Jansen beach creature (20 legs), each interactive / auto-tour / recording.
- Also shown: scorpion (per-leg servo load), robot bee, bicycle (climb/flat/sprint), four-stroke engine, pulley forces.

## Setup

Needs Node.js 20+, FFmpeg (video), Python 3 (audio).

```
npx skills add elvarofficial/teardown
npm install && npx playwright install chromium
node sims/build.mjs v8-live
```

Output `teardown-out/dist/v8-live.html`: V8 with adjustable RPM (e.g. 2400), transparent cylinders, live pressure curves, slow motion.

## Limits

Not CAD: sizes, joints, motion computed in code at run time; no tolerances, structural analysis or manufacturing export. New machines need photos, sections or video as reference, plus checks for part overlap and plausible motion.

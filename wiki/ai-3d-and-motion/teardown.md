# teardown (elvarofficial)

> Sources: IoT物联网技术 (WeChat), "AI 王炸！three.js 开源 3D 拆解模拟器 Skill", 2026-11-28
> Raw: [2026-11-28-teardown-threejs-3d-teardown-simulator-skill](../../raw/ai-3d-and-motion/2026-11-28-teardown-threejs-3d-teardown-simulator-skill.md)
> Updated: 2026-12-14

## Overview

teardown (elvarofficial/teardown, MIT) is an agent skill that builds interactive 3D teardown simulators of machines. From one sentence, the agent builds the machine in code: its look, its parts and its moving joints. teardown then packs it into a single offline HTML file that renders with three.js and needs no outside service. The machine runs live, side panels show simulated readings, and every part has a button that hides, expands or detaches it. When nobody is interacting, an automatic guided tour shows off the key mechanisms. teardown can also record the simulation to a 60fps MP4 with sound. The source article demos it in WorkBuddy, but it installs as a general agent skill. Facts here come from one Chinese tech-account article, not from the README, and star count was not collected.

## What a simulator has

- **Model in code:** casing, part structure and moving parts.
- **Motion simulation:** joints, gears and pistons move by preset mechanical logic.
- **Live gauges:** speed, pressure and angle readouts that update from the simulation state.
- **Teardown controls:** buttons to hide, expand or separate parts.
- **Viewing:** orbit, cross-sections and transparent parts.
- **Auto tour** when idle.

## What's in the repo

- **`SKILL.md`:** instructions for the agent on building in code, setting real dimensions, taking machines apart and reviewing the visuals.
- **Runtime toolkit:** bundles the machine, three.js and fonts into one offline HTML file. It records 60 fps video by screenshotting frame by frame with Playwright, and makes sound effects with the Python standard library.
- **3 official examples:** a V8 engine, a Cessna 337 landing gear, and Theo Jansen's beach creature (a 20-legged mechanism). Each comes in interactive, auto-tour and recording versions.

Other demos in the article: a robotic scorpion showing servo load per leg, a robotic bee, a bicycle drivetrain with climb, flat and sprint modes, a four-stroke engine, and a pulley-system force diagram.

## Setup

1. **Requirements:** Node.js 20+. FFmpeg is needed for video, and Python 3 for sound effects.
2. **Install:** `npx skills add elvarofficial/teardown`, then `npm install && npx playwright install chromium` in the skill directory.
3. **Smoke test:** `node sims/build.mjs v8-live` writes `teardown-out/dist/v8-live.html`. It is a V8 whose RPM you can raise (e.g. to 2400 RPM), with see-through cylinders, live pressure curves and slow motion.

## Limits

The article stresses that teardown is not CAD:
- Part sizes, joints and motion are written in code and computed at run time.
- There are no tolerances, no structural analysis and no manufacturing export. Use professional tools for engineering drawings or exact calculation.
- A new, original machine needs reference photos, cross-sections or real video to build against. You still have to check that parts don't intersect and that the motion makes sense.

It suits teaching and demonstration rather than engineering.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [img2threejs](img2threejs.md)
- [Sculta (wrong-nebula)](sculta.md)
- [Three.js Game Skills](../ai-game-creation/threejs-game-skills.md)
- [Interactive 3D textbooks and learning sites](../interactive-learning/interactive-3d-textbooks.md)
- [Papercraft](papercraft.md), another MIT three.js agent skill, for pop-up paper worlds

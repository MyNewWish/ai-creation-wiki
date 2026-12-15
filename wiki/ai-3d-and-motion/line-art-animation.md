# line-art-animation (JDhruv14)

> Sources: JDhruv14, line-art-animation GitHub README and skill, collected 2026-12-12
> Raw: [line-art-animation-readme](../../raw/ai-3d-and-motion/line-art-animation-readme.md)
> Updated: 2026-12-12

## Overview

line-art-animation (JDhruv14/line-art-animation, MIT, version 0.1.0) is an agent plugin plus a small TypeScript library. It makes animated **line-art SVG components**: ink-on-paper figures that walk, ride and react, in scenes that run from day to night.

Everything is drawn live in SVG. That keeps it sharp at any size and lets it respond to the pointer. It can also be stepped frame by frame, for checking or for exporting to video.

The plugin installs into Claude Code, Codex, GitHub Copilot CLI, VS Code, Cursor and Gemini CLI. A local MCP server, `list_kit_files` / `read_kit_file`, lets agents read the bundled kit; it uses stdio and needs no credentials or network.

Latest commit at collection: 2026-11-28.

## What's in the repo

- **The skill** (`skills/line-art-animation/` + `references/`): the workflow, plus guides for style, motion, scenes, verification, matching a reference clip and rendering video.
- **`lib/`**: four dependency-free TypeScript modules:
  - `ink.ts`: drawing primitives
  - `gait.ts`: walk/run solver
  - `motion.ts`: springs, pendulums, wind
  - `daynight.ts`: time-of-day palette
- **`examples/walker/`**: one figure in about 150 lines. A man with a briefcase crosses the card and tips his hat when clicked.
- **`examples/village/`**: a full scene with a street of machiya, a tea house and a bath house by a canal, plus:
  - villagers on schedules
  - a cat, birds and a boatman
  - lit windows and reflections
  - about a dozen interactions
- **`scripts/`**: deterministic frame capture for video, and tools for measuring a reference clip.

## How the library works

- **Figure space.** Each figure is drawn in its own space, about 95 units tall with feet on y = 120, then placed into the scene with `place(g, x, y, dir, scale)`.
- **Limbs.** Each limb is two open pen strokes around a curve through the joints. These form a paper-filled band whose lines stop short at the far end. This is the style's signature, and most of what makes the drawing read as hand-inked.
- **Gait is solved, not keyframed.** `gait({ kind: 'walk' | 'shuffle' | 'run' })` returns `{ speed, period, pose(phase) }`:
  - The planted foot slides back at exactly the travel speed.
  - The swinging foot follows a minimum-jerk path.
  - The heel peels off the toe before each step.
  - Hip height comes from what the planted legs can reach, so the body rises over each step and dips when both feet are down.
- **Clothes follow the legs.** Coats and kimono hems are drawn around the solved knees and ankles, so they open and close with the stride. Sleeves, scarves and bags swing on springs.
- **Day/night.** `palette(τ)` gives sky, paper and ink colours for any time of day. Ink is `currentColor` and paper fills carry the `pp` class, so `applyPalette()` can recolour the whole drawing. At night that means pale ink on indigo, with glowing windows and lanterns.

## The skill's workflow and rules

The skill lists failures that were "rejected in practice", each with a rule against it:
- walks that bob on a sine wave
- feet that slide
- limbs drawn as closed tubes
- rigid clothes
- whole component sets that look alike ("AI slop")
- interactions that feel like UI
- a page background that changes with the scene
- reusing characters from a reference clip

The workflow:
1. Pin the look before anything moves: pen weight, paper colour, proportions, and one or two accent colours.
2. Copy `lib/` into a Vite + TypeScript project.
3. **Build one figure or one corner first** and get approval before building the rest.
4. Animate with `gait()`, `spring()` / `pendulum()`, and keyed poses. Never animate with free sines.
5. Compose the scene as a self-contained card on a fixed page background. Interactions should be the world reacting, and pointer movement is wind.
6. Verify before showing anything:
   - typecheck
   - step through `?debug`
   - zoomed frame strips of every moving thing
   - 60 fps in a real tab
7. Optionally, match a reference clip by measuring it (`scripts/clip.ts`, `scripts/frames.sh`). Resample by time, because most social clips have a variable frame rate.
8. Optionally, render a video. `scripts/capture.ts` drives headless Chrome over the DevTools protocol and advances exactly one frame between screenshots, so output doesn't depend on machine speed. FFmpeg then encodes the frames.

## Requirements

- Node 22.18 or newer. The skill and MCP server work without `npm install`.
- The example preview needs the npm dependencies (Vite).
- Capture needs Chrome or Chromium.
- Video encoding and clip analysis need FFmpeg.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Kimodo (NVIDIA)](kimodo.md): learned motion generation, the contrast to this procedural gait solver
- [AI video creation tools compared](../ai-video-creation/ai-video-creation-tools-compared.md)
- [pixelfx](../ai-game-creation/pixelfx.md): another code-only visual kit that ships with an agent skill

# Cinetic: launch films and motion design from code, directed by your coding agent (skill + Claude Code / Codex plugin)

> Sources: Leonxlnx, cinetic GitHub README, CHANGELOG and repository metadata, collected 2026-12-25
> Raw: [cinetic-readme](../../raw/ai-video-creation/cinetic-readme.md)
> Updated: 2026-12-25

## Overview

Cinetic (Leonxlnx/cinetic, **MIT**) is a **motion-design skill for coding agents**. Give the agent a brief for a launch film, a feature demo, a product update or an explainer. **Cinetic Studio** helps it write the script, animate the artwork, cut to music and check the export. You get the film **and the code to change it**: the README's showcase changes one word, `ink = "Cobalt"` to `"Coral"`, and re-renders the palette.

**Status at collection:** 12506 stars, 780 forks, created 2026-09-28, last push 2026-12-19. The current version is v3.0.0.

## Install

- **Standalone skill:** `npx skills add Leonxlnx/cinetic --skill cinetic-studio`, or copy `skills/cinetic-studio` into your agent's skills folder.
- **Plugins:** Codex (`codex plugin marketplace add Leonxlnx/cinetic`) and Claude Code (`/plugin marketplace add Leonxlnx/cinetic`, then `/plugin install cinetic@cinetic`). Both bundle Studio and the **Cinetic 2 Remotion kit** for existing projects.
- **Local rendering:** Python 3.10+ and FFmpeg, plus optional numpy, scipy, skia-python, uharfbuzz and OpenCV. The default format is 1920 × 1080 at 60 fps.

## What v3 gives the agent

| Creative decision | What Studio provides |
|---|---|
| What moves first? | launch direction and a timed rehearsal of the script before any movie exists |
| What stays in place through a cut? | lettering and motion with measured baselines, outlines and spacing |
| How does one shot become another? | **eight compositing effects** (contour-driven transitions, pixel-grid shot matching, ink moving between shapes, light carried across a cut) |
| Which score fits? | a local "listening room" that compares tracks at matched loudness and lets an attack in the recording drive the picture |
| Where does the edit drag? | pace review (`tempo.py` finds the weak seconds), side-by-side playback and export checks on decoded frames, audio and colour |

**Renderer-agnostic:** v3 is one portable folder that works with the renderer you choose. It can start from a brief alone, or study the timing of a local reference clip while still drawing **original** artwork.

## The v2 director's method (still the backbone)

v2, released 2026-11-29, reworked Cinetic around one claim: the gap between a template video and a top studio's launch film is **direction, not effects**. Rules in its playbook include:
- **A story before a concept.** Five lines: who, what it costs today, the turn, three to five steps, the payoff. A launch film runs 30–45 s by default.
- **Pacing:** a new beat every 0.8–2.2 s.
- **Joins carry the subject.** A hard cut lands only on a musical event; never a cross-fade or an empty frame.
- **Always in motion.** Exponential curves, landings with a 12–20 frame tail, no linear ramps or one-frame pops.
- **No stock pictures.** The world is designed in code; a photo appears only when the user supplied it.
- **One thing at a time:** one subject per shot, and one line of type on screen at a time.
- **Taste rules:** no purple-to-blue gradient; a 20-point rubric where a film needs 17 to ship; a sound catalogue that refuses clichéd chimes and risers.
- **The Remotion kit:** a motion library of **192 finished pieces** in nine categories, and `frames.mjs` storyboards a film as a 36-frame contact sheet.

Each version was evaluated against fixed briefs in `evals/evals.json`, and the findings became rules in the next version.

## Licensing note

The skill is MIT. The Studio sound catalogue only *links* to recordings, which keep their own terms. Check each recording's licence and credit it in your film. The launch film and its third-party assets are separate from the skill package.

## Where it fits

- **[MotionHarness](motionharness.md)** is a browser workbench where you mark changes on an agent's motion graphics. Cinetic is the **direction and taste** layer inside the agent. The two can be combined.
- **[CineCode](cinecode.md)** and **[OpenMontage](openmontage.md)** are code-built film pipelines; see the [AI video creation tools compared](ai-video-creation-tools-compared.md) table.
- **[Seven video AI skills](seven-video-ai-skills.md)** covers other skill packs for the same job.

## See Also

- [MotionHarness](motionharness.md)
- [CineCode](cinecode.md)
- [OpenMontage](openmontage.md)
- [Seven video AI skills](seven-video-ai-skills.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [NVIDIA nano-code2video](nano-code2video.md): lean-code skill for agent-made 3D films (Blender, Three.js, GLSL, C++); 68.7% fewer tokens in NVIDIA's 23 comparisons

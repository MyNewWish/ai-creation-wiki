# Bloodshot (Anomaly): a code-first film studio for AI coding agents, where each film compiles to one deterministic ~5 MB binary

> Sources: anomalyco/bloodshot README, AGENTS.md and SKILL.md, collected 2026-12-26; @Layton_Gott (X) post, 2026-12-26
> Raw: [bloodshot-readme](../../raw/ai-video-creation/bloodshot-readme.md); [2026-12-26-bloodshot-x-post](../../raw/ai-video-creation/2026-12-26-bloodshot-x-post.md)
> Updated: 2026-12-26

## Overview

**Bloodshot** (anomalyco/bloodshot, **MIT**, 2774 stars a day after creation) lets you **write a film in code instead of clicking through five different apps**. It's written in **Blood**, Anomaly's own MIT language (anomalyco/blood). The X post credits it to "the team behind OpenCode"; the repo itself only says Anomaly.

One codebase covers:
- **3D modeling:** meshes built in code, SDF sculpting and booleans, glTF import and export.
- **Rendering:** path tracing with OpenPBR materials.
- **Simulation and characters:** fluids, fire and smoke, fracture, hair, foliage, character rigs and lip sync.
- **2D motion graphics and compositing:** kinetic type, masks, tracking.
- **Editing:** a multi-track timeline.
- **Sound:** foley and music synthesis, mixed and mastered to a loudness target.

**Each film compiles to a single ~5 MB native binary** with no third-party runtime libraries.

**Early-release warning:** it's version 0.1.0 with no backward compatibility before 1.0. Prebuilt CLIs exist for macOS arm64 and Linux x86_64; Windows is experimental from source. Hardware path tracing uses MetalRT on Apple Silicon, with a CPU/WGSL path for headless Linux.

## Why it suits agents

- **A film is a pure function of time.** Every frame renders independently and deterministically. You can preview, verify or render any frame in any order, or **split a render across many machines**, and still get the same pixels and audio. The X post's example: a 30-second 24fps film spread over 720 machines.
- **Check before you render.** A CPU verifier checks every frame for clipping, overlaps and pops in milliseconds, before any render. Agents iterate until `verify` reports CLEAN.
- **Tools for looking and measuring:**
  - `--pick x,y` inspects a pixel; `--crop` checks a region.
  - `--set name=value` tweaks typed parameters without recompiling.
  - `catalog` searches the API and examples; `measure` and `qa` score renders.
- **Ships an agent skill and rules.** `skills/bloodshot/SKILL.md` gives the loop: discover, write and verify, check stills, then render and QA, reporting what you actually watched and heard. `AGENTS.md` sets the gate: `./scripts/bloodshot check` must pass before work is done.
- **Picture and sound share one beat grid,** so a sound lands on the exact frame of the action.

## Compared with other code-built video

Like [nano-code2video](nano-code2video.md), Bloodshot builds video from code rather than diffusion. The difference is scope: Bloodshot is a **whole engine and editor in one language**, not a harness around Blender, Three.js and similar tools. That buys determinism and a single binary, but you must learn a young language whose API will change.

## Cautions

- **Pre-1.0 churn.** Both the engine and Blood (pinned to 0.0.23) will change.
- **Apple Silicon is best served.** Path tracing is fastest on Apple Silicon; Linux renders headless on the CPU or WGSL.
- **Audit the install script.** The quick install pipes a script from anoma.ly to the shell. It verifies signatures, but read it before running it.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [nano-code2video (NVIDIA nanolize)](nano-code2video.md)
- [Free repos for a code-built film studio](free-repos-film-studio-list.md)
- [MCP for Blender](../ai-3d-and-motion/mcp-for-blender.md)

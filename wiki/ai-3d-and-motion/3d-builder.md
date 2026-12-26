# 3d-builder: seven Codex skills that run a 3D project from idea to delivered render (Blender, UE5)

> Sources: alexkwok213, 3d-builder GitHub README and docs/gundam.md, collected 2026-12-24
> Raw: [3d-builder-readme-excerpt](../../raw/ai-3d-and-motion/3d-builder-readme-excerpt.md)
> Updated: 2026-12-26

## Overview

3d-builder (alexkwok213/3d-builder) is a pack of **7 Codex skills for running a whole 3D project**: brainstorming, reference reading, asset sourcing, machine checks, iteration, and render delivery in **Blender and UE5**. Its README is in Chinese and puts the split simply: the person supplies imagination and taste, and Codex picks tools, finds resources, builds, watches the output and reworks it.

Most Blender skill packs, such as [Blender Skills](blender-skills.md), teach the agent *how to model*. This one teaches *how to run a production*: when to stop and ask, how to prototype the riskiest part first, how to check its own renders, and how to count frames honestly.

**Status at collection:** brand new (created 2026-12-23, 0 stars) and **no licence file**, so all rights are reserved by default. It installs into `~/.codex/skills/` through Codex's `$skill-installer` or a ZIP.

## The seven skills

| Skill | Use it when |
|---|---|
| `using-3d-studio` | The single entry point. It coordinates stages, resumes a stalled project, or reconciles a new idea with approved work |
| `brainstorming-3d` | Exploring an idea, memory or story before production, one question at a time |
| `reading-3d-references` | Working from reference footage or historical evidence: shot continuity, choreography, a prop changing hands |
| `sourcing-3d-resources` | Choosing software, or finding and vetting plugins, models, rigs, motion clips and materials, including their licences |
| `preparing-3d-projects` | Setting up a project, changing machines, or tracking down why a scene grew |
| `iterating-3d-scenes` | Building the approved prototype, or fixing a scene that "feels off" |
| `delivering-3d-projects` | Previews, final renders, resuming a stopped render, and handing over an editable project |

## The working method

```mermaid
flowchart TD
    A[Idea, references or existing project] --> B[Concept art, storyboard or multi-angle views]
    B --> C{"Checkpoint 1: direction approved?"}
    C -->|try another| B
    C -->|yes| D[Reuse assets; test tools and the machine]
    D --> E[Prototype the riskiest few seconds]
    E --> F{"Checkpoint 2: does the real render work?"}
    F -->|not yet| G[Fix one variable, compare same shot]
    G --> E
    F -->|yes| H[Test cut + schedule + cost]
    H --> I{"Checkpoint 3: commit to final render?"}
    I -->|yes| J[Full render, verify frames and source project]
```

- **Three human checkpoints.** The person approves the direction, then the real prototype, then the test cut with its time and cost estimate. Everything between them is the agent's to iterate on.
- **Prototype where it will fail.** For a kitchen with a tree outside, the first prototype puts the tree, the window and one camera move together. It answers three questions: do the leaves hold up close; does the wind still blow after save, reopen and a move to the render machine; and does the asset's licence allow handing over its source.
- **A self-review loop:**
  1. Look at the actual render, not the script.
  2. Propose one explanation (a table leg floats: is it geometry, or a contact point too bright to show a shadow?).
  3. Run a test that tells the causes apart, with the camera and exposure fixed.
  4. Return to the original shot.
  5. Keep the change or revert it.

  Separate reviewers for space, materials, motion and camera describe what they see *before* reading the script. The README's rule: if nobody notices the rain starting, the script saying "rain" doesn't count.
- **Taste becomes something you can check.** In the radio example, a memory of a scratchy metal knob became 48 raised teeth. Zoomed out, the teeth showed as only a thin ring of highlights, so the next step is a closer shot, not more teeth.

## The numbers it teaches with

- **Share repeated meshes.** In a double helix of 56 beads, giving each bead its own mesh made the project 9,080,997 bytes. One shared mesh made it 892,487 bytes, about 90.2% smaller. Only 12 of 436,800 pixels differed, by at most 1 level. That was measured in Blender 5.2.1 LTS with Cycles; memory and render speed weren't tested.
- **Do the render maths early.** A 4-minute film at 24 fps is 5,760 frames. At one minute per frame that is 96 hours on one machine. So check cheaply first:
  - a Workbench preview for timing;
  - EEVEE for a quick look;
  - crop renders at final resolution for detail;
  - a 1080p full test cut before committing to 4K.
- **Count usable frames, not files.** 240 files present can include 6 duplicates, 3 old-version frames and 1 corrupt frame. That leaves 230 usable frames and a 10-frame gap. Progress reports give frame numbers, running jobs and a measured-rate estimate.
- **Check the machine before starting.** Save, reopen, render and read back a minimal scene, then an ordinary shot and the heaviest one. Add up memory and VRAM across concurrent jobs, and budget disk for frame sequences, caches and rollbacks. Durable rules go in the project's `AGENTS.md`, with checks proven by deliberately removing a texture in an isolated copy.

## Case study: a Gundam hangar

The repo's write-up, `docs/gundam.md`, takes a Strike Freedom Gundam model from close-ups to animation and a walkable UE5 hangar. It records three lessons:
- Single frames looked great, but the motion *between* poses didn't connect. The fix is to track who moves first and where props go.
- Materials read as metal in close-up but as a toy in wide shots.
- Time was lost before the team thought to look for existing tools.

## Related

- **[Blender Skills](blender-skills.md):** 94 craft skills (modeling, UV, export rules) under a director skill. It is the craft layer, where 3d-builder is the production-management layer, and the two could work together.
- **[Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md):** a designer's corrections in the same Codex-plus-Blender loop.
- **[Testing AI agents: 15 eval techniques](../ai-coding-agents/agent-eval-techniques.md):** the self-review loop and separate reviewers are agent-as-a-judge and judge calibration applied to renders.

## See Also

- [Blender Skills](blender-skills.md)
- [Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md)
- [blender-anything](blender-anything.md)
- [Bob](bob.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Testing AI agents: 15 eval techniques](../ai-coding-agents/agent-eval-techniques.md)
- [MCP for Blender](mcp-for-blender.md): the community agent-to-Blender bridge (formerly blender-mcp, GPL-3.0 from v2.4.0) with visual self-checks

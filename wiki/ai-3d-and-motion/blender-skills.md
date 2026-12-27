# Blender Skills

> Sources: arjun988, blender-skills GitHub README and repository metadata, collected 2026-12-10; 晚风逐云开 (WeChat), "Blender AI 建模免费开源方案：94 个技能，给独立开发者一支随叫随到的美术团队", 2026-11-18
> Raw: [blender-skills-readme](../../raw/ai-3d-and-motion/blender-skills-readme.md); [2026-11-18-blender-skills-94-skills-tech-art-team](../../raw/ai-3d-and-motion/2026-11-18-blender-skills-94-skills-tech-art-team.md)
> Updated: 2026-12-27

## Overview

Blender Skills (arjun988/blender-skills, MIT) is a skill pack that turns Cursor, Claude Code, Kiro and Codex into a "Senior Technical Art team". It runs in Blender through a Blender MCP bridge. As of collection: 6668 stars; created 2026-07-05. The skills span modeling, production, technical work, the export pipeline, art styles, horror packs, worlds, moods and gameplay-genre direction.

> **Status: Disputed**
> The README says 95 skills; the GitHub description says 94.

## How it works

- **The `blender-director` skill** analyses a request and chains specialists. For example, a request for a game-ready sci-fi rifle for Unreal Engine (low triangle count, realistic PBR) runs:
  1. hard-surface
  2. uv-workflow
  3. materials
  4. asset-optimization
  5. export-pipeline
- **Install.** Copy `.claude/skills` into your project. The README says a Claude marketplace listing is "currently under review by Anthropic".
- **Documentation** is at blender-skills.vercel.app.

## What the skills cover (second source)

A WeChat article aimed at indie developers argues that once AI writes the code, **art is the last wall**. It describes the pack in more detail. Its counts come from the article and were not recounted against the repo.

- **Four core groups:**
  - **modeling (9):** hard-surface, props, vehicles, environment, vegetation, characters, creatures and more;
  - **production (8):** sculpting, retopology, UV, materials, textures, hair, cloth and look development;
  - **technical (9):** geometry nodes, lighting, camera, rendering, compositing, animation, rigging, VFX and physics;
  - **pipeline (11):** procedural modeling, scene assembly, optimisation, LOD, collision, and **separate Unity, Unreal and Godot export skills**.

  Each engine has its own axis, material and collision-naming rules, which is what separates a game-ready asset from one that only looks right.
- **Production standards enforced:**
  - naming conventions: `SM_` for meshes, `MAT_` for materials, `UCX_` for Unreal collision;
  - **polygon budgets per asset type**, e.g. a 3000-triangle rifle or a 15,000-face creature retopology;
  - an optimisation and QA checklist as a mandatory gate before export.
- **Direction packs:**
  - extended styles: comic, noir, HD-2D, 8- and 16-bit retro, stop-motion and more;
  - an 8-sub-genre horror pack: cosmic eldritch, body horror, analog found footage, liminal space, folk horror, dream weirdcore and others;
  - **genre art direction with readability rules** for 13 game genres, e.g. fog gates as landmarks in a soulslike, and colour to guide the eye in a puzzle platformer;
  - a console-era pack, from PS1 to PS5 looks with CRT, VHS and film-grain effects.
- **Workflows:**
  - a nine-stage game-character pipeline from sculpt to rig and animation;
  - modular kits;
  - **reference-image matching**: camera match, then geometry tiers, materials and lighting, then a screenshot-comparison loop until the render matches the concept art.
- **It acts, not advises.** Work happens inside a running Blender through the BlenderMCP add-on. Setup has four steps: install uv, install the add-on, click Connect in Blender's sidebar, and restart your AI tool.
- **Caveats from the article:**
  - Complex meshes still need human review.
  - Results depend on Blender MCP and on how precise the request is: asking for a nice scene gets worse output than naming the triangle budget, style, PBR and target engine.
  - Until the marketplace listing passes review, updates are pulled manually from GitHub.

**Growth:** the article (mid-November) counted 830+ stars. GitHub showed 6668 at the first collection (2026-12-10) and 9195 on 2026-12-23.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [Scenario for Blender](scenario-blender-plugin.md), a Blender extension with cloud generation and a local MCP server for agents
- [sand3d (Sandflow)](sand3d.md)
- [Astra 3D Studio and a 20-repo open 3D studio stack](astra-3d-studio-and-20-tool-stack.md)
- [Bob](bob.md): single-binary alternative to scripting headless Blender
- [Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md): a designer's four corrections from poster to 7-second animation
- [blender-anything](blender-anything.md): phone video → measured, editable Blender room with an evidence list
- [3d-builder](3d-builder.md): seven Codex skills for running a Blender/UE5 production (checkpoints, self-review, render delivery)
- [NVIDIA nano-code2video](../ai-video-creation/nano-code2video.md): lean-code skill for agent-made 3D films (Blender, Three.js, GLSL, C++); 68.7% fewer tokens in NVIDIA's 23 comparisons
- [MCP for Blender](mcp-for-blender.md): the community agent-to-Blender bridge (formerly blender-mcp, GPL-3.0 from v2.4.0) with visual self-checks
- [LEGO-Anything (UMD + AWS)](lego-anything.md): measured checks, protected objects and rollback for agent Blender edits
- [MeshFlow](meshflow.md): research model for artist-like retopology from dense geometry (non-commercial)

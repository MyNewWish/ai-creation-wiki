# Sac's Little Prince: AI-assisted 3D game workflow (Tripo → Blender → Unity)

> Sources: Mycelium Protocol (Mushroom Research Blog), 2026-10-19; momo子讲AI (WeChat), "速:大神公开了小王子3D游戏AI完整构建流程", 2026-10-16
> Raw: [2026-10-19-sac-little-prince-ai-3d-game-production-guide](../../raw/ai-game-creation/2026-10-19-sac-little-prince-ai-3d-game-production-guide.md); [2026-10-16-little-prince-3d-game-ai-workflow-summary](../../raw/ai-game-creation/2026-10-16-little-prince-3d-game-ai-workflow-summary.md)
> Updated: 2026-12-27

## Overview

Sac (@Saccc_c) built a 3D game from *The Little Prince*, playable at littleprince.dev (titled 小王子：星辰之旅). Sac then published an X Article on how they made it. A Mushroom Research Blog post by Mycelium Protocol (CC BY 4.0) traces that tutorial and turns it into a reusable production guide. The pipeline is:
- an LLM writes the PRD
- an image model makes the references
- Tripo generates the 3D assets
- Blender, Auto-Rig Pro and Mixamo handle rigging and motion
- coding agents assemble the game in Unity

The blog separates what the creator reported from its own engineering advice. It did **not** run the project, generate assets or build the game. Its checks were source tracing, official docs and HTTP checks of the live build.

## What is known about the original

- **Sources.** A launch post with an approximately 63-second demo video, a tutorial post, and the full X Article. The blog read the article through the FxTwitter proxy, which records creation on October 15 and modification on October 17.
- **No source code yet.** The creator said complete code would go on GitHub the following week. As of the blog's October 19, 2026 check, no confirmed repository existed. It checked eight public repos under the candidate account Sac-Y. Treat lookalike or community repos as not the original.
- **Creator claims, unverified:** 16 development days and nearly three million aggregate views.
- **Not free.** The tutorial carries a Tripo promotional link. Generation services and Auto-Rig Pro (a paid Blender add-on) cost money.

## The creator's tool split

| Stage | Reported tool | Deliverable the blog asks for |
|---|---|---|
| Planning / PRD | Fable 5.1 | Scene scope, player actions, completion conditions, exclusions |
| Visual references | Image 2.5 | Consistent multi-view references plus layout and scale constraints |
| Distinctive props | Tripo H3.1 | Importable meshes, materials, provenance record |
| Character mesh | Tripo Smart Mesh P2.0 | Editable geometry that deforms |
| Rig and motion | Blender, Auto-Rig Pro, Mixamo | Bone map, skinning checks, exportable animation |
| Code and scene | Opus 5.5, with Astra for iteration, in Unity | Controls, collision, state, persistence, a target build |

The blog treats the model names as the creator's labels, not verified IDs. It advises swapping in tools by capability and recording the versions actually used.

A WeChat summary from momo子讲AI repeats the same tool split. It adds two details from the creator's tutorial:
- **Scene assembly.** Opus 5.5 drives Blender and Unity to place props from the reference, reviewing the scene from multiple camera angles and correcting differences step by step.
- **Character fixes.** Textures are generated first, and problem areas of the mesh are regenerated locally rather than redoing the whole character.

## The blog's engineering recipe

1. **Vertical slice first.** Build one courtyard: the player walks to a watering can, picks it up and waters a flower. Prototype it with cubes and a capsule. Validate the loop before paying for detailed assets. The blog's central point is that inspectable intermediate files make the pipeline reusable: PRD, asset list, bone map and an evidence folder.
2. **Lock references, then split assets.** Approve a main image, then add overhead and oblique views and a layout sketch. Build terrain, paths and walls from primitives. Generate only distinctive props separately; avoid one fused courtyard mesh. Tripo H3.1 (detailed geometry) and Smart Mesh P2.0 (controllable, editable topology) are alternatives, not consecutive stages.
3. **Asset contract.** Give each asset a stable ID and keep every version: reference, raw download, cleaned file, engine import. The example `watering_can_01` budgets 0.3 m height, 6000 triangles and 1024 px textures. For memory scale: an uncompressed 1024×1024 RGBA texture is ≈ 4 MiB, a 2048×2048 one ≈ 16 MiB.
4. **Give agents real tool connections.**
   - **Blender:** its own CLI is enough (`blender --background --python scripts/assemble_scene.py`).
   - **Unity:** officially split into three parts: the standalone **Unity CLI**, a **Pipeline package** inside a running Editor, and the CLI's optional MCP mode (`unity mcp configure claude`). It needs a Unity 6.0-or-later project. Setup: `unity auth login`, then `unity pipeline install`, `unity pipeline list` and `unity command`.
   - The old MCP server embedded in `com.unity.ai.assistant` is deprecated; `unity mcp` is not. Third-party Unity MCP projects are separate implementations.
5. **Assemble the scene in passes.** Build each prop as a prefab with separate mesh, collider, interaction anchor and script. Fix three review cameras: overhead, player view and interaction close-up. A reviewer agent compares same-camera screenshots, and each round fixes only the top three issues. Screenshots cannot prove that collision or state logic works.
6. **Character.** The creator generated the character with P2.0 from a four-view T-pose reference. Inspect the joints on the untextured mesh before binding. Stress-test the Auto-Rig Pro rig, then bake motion for export.
7. **Retarget deliberately.** Start with a minimal clip set: idle, walk, turn, pickup, carry, watering. Retarget with Auto-Rig Pro Remap and validate each Unity Humanoid Avatar. Pick a single movement authority, script or root motion, so the character doesn't move twice.
8. **Hand–prop contact.** The creator adapts a close Mixamo clip with arm IK. The blog adds an interaction contract: approach → grip → lift/carry → water → release, with exactly one system driving the can at each moment.
9. **Ship the real target.** The live WebGL build's four Brotli/loader files all returned 200, and the page shows a WebGPU compatibility message. Gameplay and frame rate were not tested. For your own build, set compression headers to match the export mode.

## Takeaways

- This is the traditional-engine counterpart to the all-in-one agent studios. Commercial generators (Tripo, Mixamo) and a paid rigging add-on feed Unity, and coding agents drive the editors through official CLIs.
- The guide's most reusable part is its discipline: acceptance checks, per-asset records, fixed review cameras, and one controller per object or motion. It offers no code; the original game's source had not been confirmed as released.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Godogen](godogen.md), which also generates assets with Tripo
- [Motion2MixamoRig](../ai-3d-and-motion/motion2mixamorig.md), which retargets onto Mixamo rigs
- [Blender Skills](../ai-3d-and-motion/blender-skills.md)
- [AI 3D and motion tools compared](../ai-3d-and-motion/ai-3d-and-motion-tools-compared.md)
- [Kidult Games' six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md), role-split coding agents for Unity 6 mobile games
- [YI Pose Reference](../ai-3d-and-motion/yi-pose-reference-library.md): faceless pose images plus copyable pose descriptions for AI image generation
- [Mercy Creek](mercy-creek.md): the all-procedural counterpart, every asset generated by scripts with Claude Code
- [PaperRoute](../game-design-cases/paperroute.md): GPT Astra + Blender browser game with a fully tracked devlog

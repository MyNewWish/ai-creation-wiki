# Motion2MixamoRig

> Sources: MaxLiu22, Motion2MixamoRig GitHub README and repository metadata, collected 2026-12-10
> Raw: [motion2mixamorig-readme](../../raw/ai-3d-and-motion/motion2mixamorig-readme.md)
> Updated: 2026-12-25

## Overview

Motion2MixamoRig (MaxLiu22/Motion2MixamoRig, Apache-2.0, Python) transfers the motion of a person in a video, or the pose in a still photo, onto an **Adobe Mixamo-rigged 3D character**. As of collection: 2279 stars; created 2026-08-29.

- **Input:** a single-person action video and a Mixamo character FBX.
- **Output:** preview videos plus a skinned `.glb`, ready for Blender or Unity.
- **Status:** experimental. Version 0.1.8 is the command-line pipeline.

## Two ways to use it

- **Blender 4.2+ Extension.** Has a one-click runtime install and runs the same pipeline in an external Python environment. Tested on macOS (Apple Silicon).
- **CLI (`m2mr`).**
  - Requires Python 3.11+ and an SMPL-X model, which is a free download.
  - The first run pulls GVHMR weights (~5 GB). `--detect-hands` pulls HaMeR hand weights (~2.7 GB).
  - Agents should start from `AGENTS.md`.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [SCAIL-2](scail-2.md)
- [Sac's Little Prince AI 3D game workflow](../ai-game-creation/sac-little-prince-ai-3d-game-workflow.md), a Blender/Auto-Rig Pro/Mixamo → Unity pipeline
- [GNM (Google)](gnm.md): monocular face capture to a 3D head and OpenXR blendshapes
- [Humanoit](humanoit.md): browser character editor exporting rigged and animation GLBs
- [RGB MoCap](rgb-mocap.md): local video → 3D motion with contact correction; retarget to Mixamo, VRM, PMX; Live Link

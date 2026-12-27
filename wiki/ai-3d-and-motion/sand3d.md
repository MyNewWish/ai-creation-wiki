# sand3d (Sandflow): 3D models as short Python programs for LLMs

> Sources: Sandflow-ai, sand3d GitHub README, collected 2026-12-19; 一页科学课 (WeChat), 100K 3D 模型开源随便用，而且它是用代码实现！, 2026-11-10; Github开源项目 (WeChat), "Sand3D 开源 10 万个代码生成的 3D 模型，AI 建模终于有了个素材库", 2026-11-13
> Raw: [sand3d-readme](../../raw/ai-3d-and-motion/sand3d-readme.md); [2026-11-10-sand3d-100k-3d-models-as-code](../../raw/ai-3d-and-motion/2026-11-10-sand3d-100k-3d-models-as-code.md); [2026-11-13-sand3d-100k-code-built-models-asset-library](../../raw/ai-3d-and-motion/2026-11-13-sand3d-100k-code-built-models-asset-library.md); [2026-12-24-sand3d-washing-machine-codex-edit](../../raw/ai-3d-and-motion/2026-12-24-sand3d-washing-machine-codex-edit.md)
> Updated: 2026-12-27

## Overview

sand3d is an Apache-2.0 Python library from Sandflow for "3D modeling in Python, built for LLMs". A 3D object is written as a short program over Blender's `bpy`: profiles, solids, edits, frames, joints and assemblies, plus organic forms such as grass, moss, trees, water and rock. The program says *how* the shape is made, part by part, so a model can write it in a few hundred tokens and a person can read it.

The WeChat article's framing: to edit a generated mesh (say, make a washing machine's door bigger), an AI must first work out which faces are the door. With a modelling program, it can find the named part and its dimensions in code, change them and rebuild.

## How it works

- **One flat API.** Everything is `s3d.<verb>`. The families are:
  - profiles (16 verbs);
  - solids and paths (19);
  - edits such as `cut`, `hole`, `fillet`, `shell` and `bend` (21);
  - frames and placement;
  - distributions such as `scatter` and `phyllotaxis` (8);
  - articulation: `joint`, `pose`, `seat`;
  - assembly and export;
  - gears, threads, materials and lights.
- **No category verbs.** There is no `chair()` or `table()`. A category is a program written *in* sand3d.
- **Named, not computed.** Parts, edges and faces are reached by name, never by hand-computed coordinates.
- **Deterministic.** The same program builds the same mesh, bit for bit, in the same environment.
- **Joints are part of the model.** The README's washing machine takes 38 lines of code: named cabinet, drum, door, drawer and dial parts, plus four joints (door hinge 0–143°, continuous drum spin, a prismatic drawer slide and a dial).
- **Exports:**
  - GLB, with joints in node extras;
  - URDF, for ROS, PyBullet, MuJoCo and Isaac;
  - USDA, using UsdPhysics and UsdLux;
  - IFC, for BIM tools such as Revit;
  - OBJ and STL.

  IFC, OBJ and STL carry the current pose without joints.
- **Prompting an LLM.** Put `docs/api.md` in the system prompt: every signature on one line, plus worked examples. `llms.txt` points a model to task guides (water, trees, terrain…) that it reads only when needed. The guidelines give eight rules for assembly programs: plan first, then details, then parts.
- **Install:** `pip install sand3d`. It runs on Python 3.13 (bpy 5.2 LTS) or 3.11 (bpy 4.5 LTS). `bpy` has no wheel for Python 3.12, nor for Intel Macs from 5.2 on.

## Token claim

The README's chart puts the median tokens per part at 4.0× sand3d's in Blender Python, 2.3× in CadQuery, 6.0× in FeatureScript and 2.0× in the Articraft SDK. The article adds the test's limits:
- it used 30 CAD parts;
- it counted code only, with the o200k_base tokenizer;
- only 9 of the 30 Blender Python results produced a correct part.

So the ratio shows the design direction, not a general result.

## Datasets

Six Hugging Face datasets of sand3d programs, under CC BY 4.0:
- Objaverse everyday objects;
- CAD mechanical parts;
- Articraft articulated objects;
- NVIDIA SimReady assets;
- AutoMate assemblies;
- a nature set.

An explorer Space lets you browse them. The article says the 10 万-plus object count comes from the original announcement post, and it advises checking each dataset's size, source and scope before use.

### Exact counts and companion repos (second source)

A second WeChat post gives exact figures for the release:

- **106,094 models**, of which **10,456 are articulated**, with about **3.6万 joints** between them.
- Its author's caveat: a large count does not mean every model is production-ready. Fine mechanisms, physical properties and simulation parameters still need checking before use.

At collection (2026-12-22) the repo had 2835 stars. Two companion repos from Sandflow:

- **comfyui-dust** (144 stars): in ComfyUI, an image or text becomes an editable sand3d program, executed into a GLB.
- **sandflow-evals**: an evaluation harness for 3D code-generation models.

## Hands-on: why code beats a mesh for edits

A reviewer gave Codex the README's front-loading washing machine with an instruction: make the door bigger, but keep the handle 4 cm from the door edge.
- **The edit.** Codex changed **one parameter**, the door diameter from 48 cm to 52 cm, and regenerated in Blender. The handle and the hinge on the other side each moved out 2 cm, and the handle stayed 4 cm from the edge.
- **Why it worked.** The code defines the handle's position as *door radius minus 4 cm*. Measuring the old mesh would have given a fixed 20 cm from the centre, which would leave the handle 6 cm from the edge after the swap. **Design rules live in the code**, so ten more sizes keep the same relationships.
- **Joints move the right parts.** Closing the door from 92° to 30° rotated the frame, glass and handle together by 62°. The body, the drum and a drawer pulled out 12 cm stayed put.
- **Exports carry joints, not animation.** Each GLB had 4 joints but **0 animation clips**. The hinge direction and the 143° limit are stored, but the motion when a player clicks has to be built in the game engine. The URDF export also records the drawer's 20 cm maximum, for robot simulation.
- **One snag.** Blender raised an error on exit; moving the cleanup step earlier fixed it with identical results.

For game designers, the reviewer's idea is a puzzle that hides a key in that half-open detergent drawer. Browse models with **Sand3D Explorer** on Hugging Face, and check each source asset's licence and attribution before commercial use.

## Caveats

- **A library, not a service.** sand3d does not turn a sentence into a model. Understanding the request and writing and running the code need a separate model or agent, and a person must check the result.
- **Check jointed exports.** Verify a jointed object's parts, motion axes and ranges in the target tool. A file that exported successfully is not a working simulation.
- **Start small.** Begin with a simple part with explicit dimensions, such as the README's 80 × 40 × 6 mm bracket with two holes, before asking for complex assemblies.

## See Also

- [Sculta](sculta.md): another engine that replaces raw `bpy` scripting for agents, in Rust with its own declarative language
- [Code Any Shape](code-any-shape.md): a trained model that writes editable Blender code from an image or mesh
- [Blender Skills](blender-skills.md)
- [Astra 3D Studio and a 20-repo open 3D studio stack](astra-3d-studio-and-20-tool-stack.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)

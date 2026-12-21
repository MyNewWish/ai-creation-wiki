# Code Any Shape (dyfcalid/code-any-shape)

> Sources: 晚风逐云开 (WeChat), 2026-12-16
> Raw: [2026-12-16-code-any-shape-image-to-editable-blender-3d-code](../../raw/ai-3d-and-motion/2026-12-16-code-any-shape-image-to-editable-blender-3d-code.md)
> Updated: 2026-12-17

## Overview

Code Any Shape turns **one image (or an existing mesh) into a short, editable parametric script** that rebuilds the object in Blender. Ordinary image-to-3D tools output a triangle mesh that is hard to edit (a "dead mesh", 死网格). It comes from Johns Hopkins University, UIUC, Stanford and other teams, and was open-sourced in December 2026.
- **Model:** a 4B-parameter vision-language model fine-tuned from Qwen3.5-4B.
- **Licence:** code and weights are Apache-2.0, so commercial use is allowed. An optional extra package is GPL (see Caveats).
- **Repo:** github.com/dyfcalid/code-any-shape. There is also a Hugging Face demo.

## How it works

- **Output is code with named constants.** A gear image yields a script with `TEETH = 24` near the top. Set it to 36 or 48, rerun, and the pitch and outer diameter regenerate geometrically. In the skateboard example, `cas generate examples/images/skateboard.png` writes a 21-line `outputs/skateboard.py` that starts with `LENGTH = 1.02`, `WIDTH = .372`, `RADIUS = .054` and `DECK_RIBS = 3`. Changing the radius from `.054` to `.08` and running `cas run outputs/skateboard.py` rebuilds `skateboard.glb` in 0.6 s.
- **Mesh in, code out.** It also takes GLB, OBJ, STL, PLY and FBX files. It renders them as grey models from its training views, then infers the editable code. In effect it reverse-engineers an existing mesh.
- **GeoFunc, a small language instead of raw `bpy`.** GeoFunc is a functional geometry language embedded in Python, installed with `pip install geofunc`. It has 86 pure functions in 11 categories under a `gf` namespace. A program needs no imports and defines a single `geometry()` function. Each operation has one canonical form, so results in Blender are deterministic. The authors' argument: LLMs writing the long, messy Blender Python API make syntax errors, and agents then loop render → inspect → fix at a cost of dollars and minutes per object.
- **One pass, no retry loop.** The model was trained on CAS-600K, 600K image–3D–code triples. It writes the program in a single feedforward pass.

## Reported results (official, unreplicated)

These come from CAS-Bench: 2,000 objects across mechanical parts, architecture, furniture, vehicles and organic forms.

| Measure | Code Any Shape 4B | Comparison |
|---|---|---|
| Generation success rate | 80.7% | 47.5%, 44.3% and 36.0% for three top closed-source models writing Blender Python in one shot |
| Accuracy vs cost (20 test entries) | F@0.02 of 80.5 at $0.0027 per inference | said to match flagship coding agents' accuracy at about 1/200 of their cost |

## Caveats

- **Pinned to Blender 5.0.1.** Other versions build different meshes. Point `GEOFUNC_BLENDER` at that exact binary and run `geofunc doctor` to check.
- **Local hardware.** Running it locally needs Linux, Python 3.11+ and an NVIDIA GPU with 16GB of VRAM. For batch work, install the vLLM extra (`pip install -e ".[vllm]"`) and run `cas generate --backend vllm`.
- **Photos need preprocessing.** The model was trained on clean, single-view grey renders, so cluttered real photos degrade results. Two fixes:
  - remove the background with rembg, then turn MoGe-2 normals into a grey render
  - reconstruct a coarse mesh with SAM 3D Objects, then feed that mesh to Code Any Shape
  
  The Hugging Face demo does this preprocessing for you and needs no local setup.
- **GPL extra.** The optional `geofunc-extra-objects` package (helix and lathe features, derived from an old Blender add-on) is GPL-2.0-or-later. Keep it isolated in commercial builds.

## Where it fits

It belongs to the "assets as code" family. Its siblings in this wiki:
- [img2threejs](img2threejs.md) uses a host agent with vision-gated passes to write Three.js code.
- [Sculta](sculta.md) replaces `bpy` with its own pipe language for agents to write.

Code Any Shape instead trains a small dedicated model to write a constrained Blender DSL in one shot. That makes it cheap per object, but it is tied to one Blender version.

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Sculta](sculta.md)
- [img2threejs](img2threejs.md)
- [Blender Skills](blender-skills.md)
- [sand3d (Sandflow)](sand3d.md): short, named-part Python modelling programs for LLMs, with six program datasets
- [TRELLIS.2 (Microsoft)](trellis-2.md): MIT 4B image-to-3D model with PBR materials and full training code

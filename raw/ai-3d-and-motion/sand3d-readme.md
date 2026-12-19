# sand3d (Sandflow-ai/sand3d) — README snapshot

> Source: https://github.com/Sandflow-ai/sand3d (README.md at commit b9d392fac95fc0f327190f7f816c79458b9aefff, committed 2026-12-18)
> Collected: 2026-12-19
> Published: Unknown

> **Note:** Apache-2.0 licensed; README snapshotted whole with image tags removed. Star count not collected.

# sand3d

**3D modeling in Python, built for LLMs.**

sand3d is a Python library for writing 3D objects as short programs: profiles, solids,
edits, frames, joints and assemblies, and the forms of nature (grass, moss, trees, water,
rock), over Blender's `bpy`. A program says *how* a shape is made, part by part and in its
own words, so a model writes it in a few hundred tokens and a person can read it.

<p align="center"></p>

<p align="center">
  <a href="https://sandflow.ai/sand3d/">&nbsp;Website</a> ·
  <a href="https://sand3d.sandflow.ai/">&nbsp;Docs</a> ·
  <a href="https://huggingface.co/collections/Sandflow/sand3d-6aec268fbdcd3bc174236168">&nbsp;Datasets</a> ·
  <a href="https://huggingface.co/spaces/Sandflow/sand3d-explorer">&nbsp;Explorer</a>
</p>

<p align="center">
  <a href="https://github.com/Sandflow-ai/sand3d/blob/main/LICENSE"></a>
  
  
  <a href="https://github.com/Sandflow-ai/sand3d/actions/workflows/tests.yml"></a>
</p>

## Why sand3d

[Chart, alt text kept: Tokens per part, median: the same part takes 4.0 times sand3d's tokens in Blender Python, 2.3 in CadQuery, 6.0 in FeatureScript, 2.0 in the Articraft SDK]

<p align="center"><br>
<a href="https://sand3d.sandflow.ai/tokens.html">How it is measured, part by part</a></p>

- **Short.** A part takes 2 to 6× fewer tokens than the same part in Blender Python, CadQuery or FeatureScript ([details](https://sand3d.sandflow.ai/tokens.html)).
- **One file to prompt.** Every signature, one line each, in [the API](https://sand3d.sandflow.ai/api.html); a short guide per technique (water, trees, terrain…) is read only when a task needs it.
- **Named, not computed.** Parts, edges and faces are reached by name, never by hand-computed coordinates.
- **Deterministic.** The same program builds the same mesh, bit for bit, in the same environment.

## A whole object, part by part

<p align="center"></p>

A front-loading washing machine in 38 lines of code ([play it and read it](https://sand3d.sandflow.ai/gallery.html)):
the cabinet, the drum, the door with its glass and handle, the detergent drawer and the dial,
each a named part, and four joints that say how they move.

```python
door = s3d.group("door", ring, glass, handle)                      # the handle and the glass move with it
s3d.joint("door_hinge", door, hinge, axis="-Z", range=(0, 143))
s3d.joint("drum_spin", drum, front.move(0, 400), kind="continuous")
s3d.joint("drawer_slide", drawer, top_band.move(150), kind="prismatic", axis="+X", range=(0, 200))
s3d.joint("dial_turn", dial, top_band.move(-150), kind="continuous")
return s3d.assembly("washing_machine", cab, drum, door, drawer, dial, front=front)
```

## Export: GLB, URDF, USD, IFC, OBJ, STL

One call; the file's extension names the format; lengths in metres.

```python
s3d.export(machine, "washer.glb")    # or .urdf, .usda, .ifc, .obj, .stl
```

| format | what it carries | for |
|---|---|---|
| **GLB** | meshes, materials, the joints in each node's extras, at the current pose; points, spots and suns, their size in extras | the web, viewers, game engines |
| **URDF** | a link per moving part, its joints and their limits, at rest; OBJ meshes beside it | ROS, PyBullet, MuJoCo, Isaac |
| **USDA** | the same tree in OpenUSD (UsdGeom, UsdPhysics), with the materials and every light (UsdLux) | Omniverse, Isaac Sim, USD pipelines |
| **IFC** | the part tree as an IFC4 project — assemblies, a proxy per part, triangulated face sets, the materials, a light fixture per point or spot | Revit, ArchiCAD, Tekla, BIM |
| **OBJ** | meshes in the root's tree at the current pose, Y up, with a mean colour per part for callable colours | any 3D tool |
| **STL** | meshes in the root's tree at the current pose, binary, Z up | any 3D tool, slicers |

`.usd`, `.usdc` and `.usdz` come from the `.usda` through USD's own tools (`usdcat`,
`usdzip`). Revit's own `.rvt` is written by Revit alone — no library writes one — so
`export` names `.ifc` for it, the open standard (ISO 16739) Revit opens and links.

`export` writes meshes and sand3d lights where the format supports them. Curves, text
objects and anything else added with raw `bpy` are left out. Convert them to meshes first,
or use Blender's own exporters.

GLB, URDF and USDA also follow joints to parts outside the root's tree. IFC, OBJ and STL
follow Blender parenting only.

IFC exports the current pose, without joints. Its `GlobalId` values depend on geometry
and placement: editing or moving a part can change its ID, and identical parts in separate
models can share one. Do not use them to track parts across exports.

## Install

Python 3.13 (recommended) or 3.11. Blender comes with it, as the `bpy` module: 5.2 LTS on
Python 3.13, 4.5 LTS on Python 3.11; CI runs bpy 5.2.
NumPy ships with the `bpy` dependency; no other dependency is needed.

```bash
pip install sand3d        # or, in a uv project: uv add sand3d
```

`bpy` has no wheel for Python 3.12, nor for Intel Macs from 5.2 on: there, use Python 3.11.

## A first program



```python
import sand3d as s3d

def bracket(w=80, d=40, t=6, hole_d=6.6, pitch=50):
    plate = s3d.extrude("plate", s3d.rect(w, d, r=4), t)
    s3d.hole(plate, hole_d, on=s3d.grid(2, 1, pitch, 0))
    s3d.fillet(plate, 1, edges="top")
    return plate

s3d.export(bracket(), "bracket.glb")
```

Millimetres by default. Every verb with code that runs and its render: [the quickstart](https://sand3d.sandflow.ai/quickstart.html);
objects to play joint by joint: [the gallery](https://sand3d.sandflow.ai/gallery.html); every signature: [the API](https://sand3d.sandflow.ai/api.html).
The programs themselves: [docs/examples/](https://github.com/Sandflow-ai/sand3d/tree/main/docs/examples/) and [programs/](https://github.com/Sandflow-ai/sand3d/tree/main/programs/).

## Give it to your LLM

Put [docs/api.md](https://github.com/Sandflow-ai/sand3d/blob/main/docs/api.md) in the system prompt: the rules of the vocabulary, every
signature, and worked examples; [llms.txt](https://github.com/Sandflow-ai/sand3d/blob/main/llms.txt) points a
model at it, and at the task guides it reads on demand. For objects of several parts, [the guidelines](https://sand3d.sandflow.ai/guidelines.html) give
the eight rules of an assembly program: the plan first, then the details, then the parts.

## What is in it

Everything on one flat `s3d.<verb>` surface:

| family | verbs |
|---|---|
| profiles | `rect` `circle` `slot` `polygon` `poly` `arc` `spline` `superellipse` `text` `offset` `stroke` … (16) |
| solids and paths | `extrude` `revolve` `sweep` `loft` `wire` `helix` `box` `cylinder` `tube` `sphere` `torus` `dome` `hull` `field` `fill` `waves` … (19) |
| edits | `cut` `join` `intersect` `split` `hole` `pocket` `fillet` `chamfer` `shell` `dent` `bend` `twist` `taper` `displace` `smooth` `blend` … (21) |
| frames and placement | `Frame` `face` `edge` `bbox` `local` `at` `transform` `grid` `ring` `along` `snap` `lay` |
| distributions | `Frames` `scatter` `tufts` `branches` `phyllotaxis` `spiral` `vary` `noise` (8) |
| articulation | `joint` `pose` `seat` |
| assembly | `group` `assembly` `attach` `export` `units` `fingerprint` … (8) |
| parts, materials and lights | `gear` `knurl` `thread` `material` `light` |

No category verbs (`chair()`, `table()`): a category is a program written *in* sand3d.

## Datasets

sand3d programs for six sources of 3D objects, on Hugging Face under CC BY 4.0.

<p align="center"></p>

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://huggingface.co/datasets/Sandflow/sand3d-objaverse"></a><br>
      <a href="https://huggingface.co/datasets/Sandflow/sand3d-objaverse"><b>sand3d-objaverse</b></a> · Objaverse<br><sub>Everyday objects from Objaverse, each rebuilt as a program.</sub></td>
    <td width="33%" valign="top"><a href="https://huggingface.co/datasets/Sandflow/sand3d-cad"></a><br>
      <a href="https://huggingface.co/datasets/Sandflow/sand3d-cad"><b>sand3d-cad</b></a> · CAD<br><sub>Mechanical parts from public CAD models.</sub></td>
    <td width="33%" valign="top"><a href="https://huggingface.co/datasets/Sandflow/sand3d-articraft"></a><br>
      <a href="https://huggingface.co/datasets/Sandflow/sand3d-articraft"><b>sand3d-articraft</b></a> · Articraft<br><sub>Articulated objects from Articraft, their joints declared.</sub></td>
  </tr>
</table>
<table>
  <tr>
    <td width="33%" valign="top"><a href="https://huggingface.co/datasets/Sandflow/sand3d-simready"></a><br>
      <a href="https://huggingface.co/datasets/Sandflow/sand3d-simready"><b>sand3d-simready</b></a> · SimReady<br><sub>Simulation-ready assets from NVIDIA SimReady.</sub></td>
    <td width="33%" valign="top"><a href="https://huggingface.co/datasets/Sandflow/sand3d-automate"></a><br>
      <a href="https://huggingface.co/datasets/Sandflow/sand3d-automate"><b>sand3d-automate</b></a> · AutoMate<br><sub>Mechanical assemblies from AutoMate, each part a function of its program.</sub></td>
    <td width="33%" valign="top"><a href="https://huggingface.co/datasets/Sandflow/sand3d-nature"></a><br>
      <a href="https://huggingface.co/datasets/Sandflow/sand3d-nature"><b>sand3d-nature</b></a> · Nature<br><sub>Plants, trees, rocks, corals and fungi, built with the organic verbs.</sub></td>
  </tr>
</table>

Browse them in [the explorer](https://huggingface.co/spaces/Sandflow/sand3d-explorer), or all six in [the collection](https://huggingface.co/collections/Sandflow/sand3d-6aec268fbdcd3bc174236168).

## Citation

If you use sand3d in your work, please cite it. `CITATION.cff` holds the same, and GitHub
shows it as "Cite this repository".

```bibtex
@misc{sand3d2026,
  author = {Neveu, Thibault and Loy, Andr{\'e}a},
  title  = {sand3d},
  year   = {2026},
  note   = {Version 1.8.0},
  url    = {https://github.com/Sandflow-ai/sand3d}
}
```

## Contributing and license

How the library is built, tested and versioned: [CONTRIBUTING.md](https://github.com/Sandflow-ai/sand3d/blob/main/CONTRIBUTING.md).
Apache License 2.0: see [LICENSE](https://github.com/Sandflow-ai/sand3d/blob/main/LICENSE).

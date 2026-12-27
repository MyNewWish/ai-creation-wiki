# MeshFlow (Meta AI + HKUST): turn dense geometry into an artist-like mesh in about a second (non-commercial)

> Sources: facebookresearch/meshflow README, requirements and LICENSE, and Hugging Face model metadata, collected 2026-12-27
> Raw: [meshflow-readme-excerpt](../../raw/ai-3d-and-motion/meshflow-readme-excerpt.md)
> Updated: 2026-12-27

## Overview

**MeshFlow** is a CVPR 2026 Highlight paper and code release from Meta AI and HKUST (597 stars at collection). It **generates artist-like meshes in ~1 second**. You give it **input geometry** (a mesh or point cloud), and optionally a **reference image**, and it outputs a new mesh as `.glb`: clean, sparse topology of the kind an artist would model, rather than the dense triangle soup most image-to-3D models produce.

**Licence: FAIR Noncommercial Research License** for both code and weights, and the Hugging Face weights are **gated with manual approval**. Fine for research and personal experiments, **not for commercial games or products**.

## How it works

| Module | Role |
|---|---|
| MeshFlowVAE | Encodes mesh topology into continuous latents; decodes vertices, normals and adjacency |
| MeshFlowDiT | Flow matching on those latents, conditioned on the input surface (voxel RoPE) and optionally an image |
| DINOv3 encoder | Visual tokens for the optional reference image |
| Pipeline | Sample the input surface → flow matching → decode the mesh |

The input is a **geometry condition**: MeshFlow re-creates the shape with artist-style topology. It doesn't invent a shape from a prompt. Pair it with a shape generator, using something like [TRELLIS.2](trellis-2.md) or another [image-to-3D model](image-to-3d-model-quick-pick.md) to get the shape, then MeshFlow to get usable topology.

## Using it

- **Try it online first.** A Hugging Face Space demo exists. Locally there's a Gradio app (`gradio_app.py`), or the Python pipeline: `MeshFlowPipeline.from_pretrained(...).run(mesh=..., image=None, steps=28)`.
- **Setup.** An NVIDIA GPU with CUDA: requirements pin torch==2.8.0 with CUDA 12.8 wheels, and `torch.compile` is on by default.
- **Vertex budget.** 4096 vertices by default; input meshes should respect it. A `num_verts` control roughly sets output density when the config enables it.
- **Image conditioning is the extra hurdle.** It needs **DINOv3** weights, which you request separately from Meta. Mesh or point-cloud-only use skips it.
- **Measuring.** `evaluate.py` reports Chamfer and Hausdorff distances against reference meshes.

## For game and animation pipelines

- **Where it fits:** the clean-up step between an AI-made dense mesh and one a game engine or rigger can use. Sparse, artist-style topology is lighter, easier to UV and rig, and closer to what Blender users would build by hand.
- **The catch is the licence.** For shipped work, stick to permissively licensed tools in the [3D tools comparison](ai-3d-and-motion-tools-compared.md) or do the retopology yourself, for example with [Blender skills](blender-skills.md).

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [TRELLIS.2 (Microsoft)](trellis-2.md)
- [Image → 3D model quick pick](image-to-3d-model-quick-pick.md)
- [Blender skills](blender-skills.md)

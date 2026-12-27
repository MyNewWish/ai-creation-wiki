# MeshFlow README excerpt (facebookresearch/meshflow)

> Source: https://github.com/facebookresearch/meshflow
> Collected: 2026-12-27
> Published: Unknown (repository created 2026-05-27; last push 2026-09-02)

> **Note:** Excerpt only. The code and weights are under the FAIR Noncommercial Research License (v1, May 26, 2026), not a permissive licence, so the README is not reproduced. Repository metadata at collection: 597 stars, 34 forks, Python. Hugging Face model facebook/meshflow: licence fair-noncommercial-research-license, gated (manual approval), 77 likes. Requirements pin torch==2.8.0 with CUDA 12.8 wheels, diffusers==0.38.0 and gradio==6.6.0.

## Facts the wiki cites

- MeshFlow: Efficient Artistic Mesh Generation with MeshVAE and Flow-based Diffusion Transformer, CVPR 2026 Highlight, by Weiyu Li, Antoine Toisoul, Tom Monnier, Roman Shapovalov, Rakesh Ranjan, Ping Tan and Andrea Vedaldi (Meta AI; HKUST).
- MeshFlow generates artist-like meshes in ~1 second with MeshVAE + flow-matching DiT, using input geometry and an optional reference image.
- Modules: MeshFlowVAE encodes mesh topology into continuous latents and decodes verts, normals and adjacency; MeshFlowDiT does flow matching on latents with voxel RoPE and optional image cross-attention; DINOv3Encoder gives visual tokens for optional reference-image conditioning; MeshFlowPipeline runs surface sampling, flow matching and VAE decode end to end.
- Input is a mesh or point cloud used as the RoPE geometry condition; output is exported as .glb. Example call uses steps=28 and guidance_scale=2.5, which only matters when an image is given.
- Reference-image conditioning needs DINOv3, whose backbone weights must be requested through Meta's DINOv3 download page (default dinov3_vitl16); mesh or point-cloud-only inference does not load DINOv3.
- Input meshes should respect the configured vertex budget (mesh_model.num_latents, 4096 by default); a num_verts control roughly sets the generated mesh's vertex count when the config enables it.
- An online demo runs on Hugging Face Spaces (facebook/meshflow), and a local Gradio app is included; torch.compile is on by default on CUDA. Evaluation reports Chamfer and Hausdorff distances. Optional RMBG background matting.

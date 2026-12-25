# RGB MoCap (toyxyz): local video-to-3D motion capture with contact correction and retargeting to Mixamo, VRM and PMX

> Sources: toyxyz/toyxyz_RGBMocap README and repository metadata, collected 2026-12-25; AI for Frontend (WeChat), "目前最好的一款开源AI动辅工具：将视频中人物动作映射到3D人物模型上", 2026-12-02
> Raw: [rgb-mocap-readme](../../raw/ai-3d-and-motion/rgb-mocap-readme.md); [2026-12-02-rgb-mocap-video-to-3d-character-motion](../../raw/ai-3d-and-motion/2026-12-02-rgb-mocap-video-to-3d-character-motion.md)
> Updated: 2026-12-25

## Overview

RGB MoCap is a **native Windows app that turns ordinary video into editable human animation**, with all the AI running locally. There are experimental Linux and Apple Silicon branches.

- **Pipeline:** pick the person, reconstruct 3D motion, apply foot and palm **contact correction**, then **retarget** onto your own Mixamo FBX, VRM or PMX (MMD) character. Export FBX, BVH or VMD.
- **Live and automated use:** it can stream to Blender or to **Unreal Live Link**, including MetaHuman, and it has a CLI.

**Status at collection:** 5930 stars, 782 forks, created 2026-10-26, last push 2026-12-22.

The WeChat reviewer calls it the best tool of its kind they've tried. Feet stay planted, and the limbs don't clip through the body the way they did when they mapped the motion with Blender's Auto-Rig add-on instead.

## What it can do

- **Several motion models.** ExMR is the default; FlowHMR and GVHMR are included. MAMMA (multi-camera), PromptHMR, GEM-X and the experimental first-person hands tool ViDiHand2 each need their own setup command.
- **Multi-person and multi-camera capture,** plus optional SAM 3.1 person tracking by text prompt or click.
- **Face capture:** CPU face tracking that exports ARKit-style coefficients or an Unreal Live Link Face CSV. Compatible characters carry the expressions into FBX or PMX VMD.
- **Motion is kept separate from characters.** Reconstructed motion lives in the project, so you can retarget to other characters later **without rerunning the AI**, up to 8 characters per project.
- **Experimental object tracking** and object FBX export.
- **Agent-friendly setup.** An `AGENTS.md` and agent guide let Codex or a similar agent install it and prepare models for you.

## Picking a model by VRAM

The reviewer's notes on a 16 GB Quadro P5000, an older Pascal card:

| Model | Approx. peak VRAM | Use |
|---|---|---|
| ExMR | ~11GB normal, ~4GB in Low Memory mode | default first choice |
| GVHMR | ~5GB | fallback for low VRAM or CUDA errors |
| FlowHMR | 10–15GB | when you have the VRAM and want its results |

Start with ExMR in Automatic or Low Memory mode. On CUDA errors, switch to GVHMR. Pascal cards can clash with newer PyTorch, and plenty of system RAM helps.

## Install tips

- **Use a short folder path.** Clone into something like `C:\RGBMoCap`, run `install.cmd`, then start `RGBMoCap.exe`. Long or non-English paths cause trouble.
- **Download only the weights you need** in Model Manager. Some need an account and manual download.
- **Smart App Control can block it.** In On mode, Windows 11's Smart App Control may block the app's unsigned private Python runtime.
- **Extra build tools for some models.** MAMMA and PromptHMR also need VS 2022 C++ Build Tools and CUDA 12.8.

## Retargeting pitfalls (Mixamo)

- **"Unable to pack file ... not found".** The FBX references textures that no longer exist, which is common after conversion through other 3D tools. Open it in Blender, fix or delete the missing textures, then pack resources and re-export a clean FBX.
- **Head faces backward after retargeting.** This is a rest-pose or orientation mismatch. Download a fresh **T-Pose, With Skin** character from Mixamo, check that it faces forward in Blender, rotate it 180° on Z and apply the rotation if needed. Alternatively, rotate the Hips 180° and bake the action.
- **Best footage:** the whole body in frame, from a fixed camera if possible.

## Licences: the code is MIT, the models are not

The MIT licence covers RGB MoCap's own code. **It doesn't cover the model weights, registered body models (SMPL-X, SMPL-H) or other third-party assets**, which keep their own terms.

The README gives settings for motion **intended for commercial use**:
- **Model:** use FlowHMR with the SOMA-X body model instead of the default SMPL-H. For moving footage, use Meta's VGGT-1B-Commercial camera model, which requires an access request. Turn HaMeR finger refinement off.
- **The catch:** FlowHMR's model card allows commercial use of the *generated motion*, but limits the *pretrained weights* to non-commercial educational, research and nonprofit use. Check that your use of the weights is allowed before running paid production.
- **Your inputs:** you also need the rights to your footage and characters.

## Where it fits

- **Video in, animation out.** The reviewer expects the workflow to become generating a character video with AI first, then extracting the motion here.
- **Related tools:** [Motion2MixamoRig](motion2mixamorig.md) covers similar retargeting, and [GNM](gnm.md) is Google's parametric face and body model with its own fitting stack. The [Grinmoon](../game-design-cases/grinmoon.md) fighting game used GEM-X, one of RGB MoCap's optional models, to pull skeleton motion from generated video.

## See Also

- [Motion2MixamoRig](motion2mixamorig.md)
- [GNM](gnm.md)
- [Humanoit](humanoit.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)

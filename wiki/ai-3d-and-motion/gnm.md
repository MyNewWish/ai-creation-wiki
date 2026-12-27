# GNM (Google): an Apache-2.0 3D head model with monocular fitting

> Sources: Google, GNM GitHub README and package docs, collected 2026-12-21; GH开源捕手 (WeChat), Google开源3D数字人GNM登顶榜一！能复刻到牙齿和舌头, 2026-12-20; README and GNM Body guide update collected later; AiBot机器人对话 (WeChat), "谷歌小绿人开源 3 天被玩明白了", 2026-12-25; 开源星探 (WeChat), "10.1K Star！谷歌甩出开源\"数字人模具\"", 2026-12-27
> Raw: [gnm-readme](../../raw/ai-3d-and-motion/gnm-readme.md); [2026-12-20-google-gnm-3d-head-model-teeth-and-tongue](../../raw/ai-3d-and-motion/2026-12-20-google-gnm-3d-head-model-teeth-and-tongue.md); [gnm-readme-2026-12-21](../../raw/ai-3d-and-motion/gnm-readme-2026-12-21.md); [2026-12-25-gnm-dance-video-to-3d-character](../../raw/ai-3d-and-motion/2026-12-25-gnm-dance-video-to-3d-character.md); [2026-12-27-gnm-10k-stars-photo-to-3d-face](../../raw/ai-3d-and-motion/2026-12-27-gnm-10k-stars-photo-to-3d-face.md)
> Updated: 2026-12-27

## Overview

GNM ("Generative aNthropometric Model", pronounced like *genome*) is Google's family of parametric 3D human models, a kind of 3D Morphable Model, together with a perception stack for fitting them. Two parts are released so far:
- **GNM Head:** a high-fidelity statistical model of the head and face. Its technical report came out in July (arXiv 2607.23687).
- **GNM Prediction:** a suite that turns ordinary photos or monocular video into 3D GNM Head meshes and OpenXR blendshapes. It was released on 2026-12-17.

The whole ecosystem, code and weights, is **Apache-2.0**, so commercial use is allowed. The article stresses that this is the real news, since most good open face models have been non-commercial. When the article was written, the repo had 3,071 stars and topped a GitHub trending chart.

## GNM Head

- **Internal anatomy.** Eyeballs, teeth and tongue are part of the controllable mesh, so an open mouth doesn't reveal an empty shell.
- **Disentangled controls.** 253 identity components and 383 expression components, plus head pose.
- **Four backends.** NumPy, JAX, PyTorch and TensorFlow.
- **UDIM texture layout.** Each region (skin, eye interiors, mouth…) gets its own tile, the convention DCC tools and game pipelines use.
- **Checkpoints.** Downloaded from Hugging Face or Kaggle, with no application form.
- **One mesh, fine-grained parameters.** A single 17,821-vertex topology. Identity splits into head, eyeball and teeth components, and expression into left eye, right eye, lower face, tongue and iris. Values typically stay within ±3 standard deviations, which keeps faces plausible.
- **Semantic samplers.** `ExpressionSampler` turns a label such as *happy* or *surprise* into expression parameters. `IdentitySampler` turns gender and ethnicity attributes into identity parameters. This is handy for generating varied NPC heads without hand-tuning hundreds of coefficients.
- **UDIM tiles 1001–1007.** Face skin, the inside and outside of each eye, teeth and gums, and tongue each get a tile. For example, skin can use a 2048×2048 texture while the eyes use 128×128.

## GNM Prediction: video to a driven character

| Stage | What it does |
|---|---|
| GNM Landmarks Regressor (GLR) | 729 dense 2D face and inside-the-mouth landmarks with uncertainty. Two presets: `vit_large` (~1.6 GB) and `edge_xxs` (~33 MB, for mobile and edge). A tracker follows the face across frames without re-detecting every frame |
| GNM Mesh Regressor (GMR) | Feed-forward estimate of identity, expression and pose from a tightly cropped face |
| Fitter (JAX) | Refines against the landmarks with priors, anatomical and collision constraints and temporal smoothness. Can solve one shared identity across several photos or a whole video |
| OpenXR Mapper | Converts the 383 expression parameters into 68 standard OpenXR blendshapes to drive XR runtimes, game engines and rigs. Optional temporal smoothing, wink and tongue post-processing |

The Fitter has four modes:
- one person, one image;
- **one person, several photos** (a shared identity, with each photo's expression solved separately; useful for a more accurate avatar from a few angles);
- unrelated images in a batch;
- one person's video (shared identity plus temporal smoothing).

The pitch for AI video and XR teams: a normal camera replaces an optical motion-capture studio, and the Apache licence removes the need for licence negotiations.

Google says the models were trained only on consented or synthetic data. It also says the fitted parameters are not uniquely identifying: they are for reconstruction and animation, not for recognising people.

## GNM Body preview (2026-12-21)

Google released a **preview of GNM Body** on 2026-12-21: one unified, differentiable model of the full body, head/face and hands. It runs on NumPy, JAX, PyTorch and TensorFlow under Apache 2.0, with Python 3.12+.
- **One mesh:** a single 37,105-vertex topology covering skin, hands, eyeballs, teeth/gums and tongue.
- **Identity (352 dims):** 61 bone-aligned skeletal scale modes are kept separate from 291 surface and part modes, so proportions and soft tissue can be edited independently. Limbs scale together through a correlated skeletal mapping.
- **Expressions (383 dims):** shared with GNM Head.
- **Pose (195 DoFs):** 64 bone-aligned control joints plus 24 procedural twist helpers, to avoid the "candy-wrapper" collapse at twisted joints without learned correctives.
- **Preview limits:** this first release is **purely linear**, with no trained pose correctives. Weights download on first use from Hugging Face or Kaggle.

At collection the repo had 9792 stars and 882 forks; a later check found 10285 stars.

## Community use: video → GNM → your character

Three days after release, Japanese developer studio_yebisu posted demos of GNM working as a **retargeting bridge**:
- **Face:** a real person's expressions drive the green GNM head in real time, and an anime character copies them, keeping bared teeth and head tilts.
- **Body:** a second demo shows the green model and an anime character **dancing together** with GNM Body.

The pitch is low-cost motion capture: a phone video or a dance clip replaces mocap suits, markers and multi-camera rigs. It suits VTubers, indie animation and AI game NPCs.

Caveats:
- These are third-party demos, described by one article.
- The official Prediction suite fits **heads**. Whole-body transfer from video still needs body tracking from elsewhere, plus the preview-quality Body model.
- **Community bridges** mentioned by the article: a ComfyUI plugin (ComfyUI-MFM) and a Houdini asset (gnm-houdini). They aren't part of Google's repo, so check them before use.
- **Rights:** learning motion from someone else's dance video raises the creator's copyright. Clear the rights before commercial use.

## Installing

- **Base:** Python 3.12+, then `pip install -e ".[all]"`. CI runs on Linux, macOS and Windows.
- **Prediction only:** `pip install -e ".[predict-all]"` installs just the Prediction suite with JAX and rendering. `fit_gnm_to_image.py` and `fit_gnm_to_video.py` run on a bundled sample if you give no input. If Hugging Face is slow, weights can load from Kaggle or a local folder. No GPU is needed.
- **Rendering:** uses Mitsuba and Dr.Jit on the CPU through LLVM, unless you render on an NVIDIA GPU.
- **Windows pitfall:** the PyPI wheels lack `LLVM-C.dll`. Install `libllvm-c19` from conda-forge, not `libllvm19`.
- **Video examples:** need `ffmpeg` on PATH. The article suggests trying the Colab notebook first.

## Limits

- **Body is only a preview.** GNM Body arrived as a preview on 2026-12-21 (see below). It is purely linear, with no trained pose correctives, so don't expect Head-level precision for full-body work yet. Prediction still fits heads only.
- **Single cropped face per model call.** For multi-person video you add your own face detection and tracking.
- **Disputed: temporal smoothing.** The article says there is no temporal smoothing, but the Prediction README lists a cross-frame tracker, a temporal-smoothness term in the Fitter and optional smoothing post-processors. The smoothing lives in the pipeline, not in the per-frame models.
- **No eye gaze in OpenXR output.** The 8 eye-gaze blendshape channels always output 0.0. The article adds that the mapper supports only the v4.0 383-dimension coefficients.
- **Geometry only.** Output is untextured geometry with no skin colour or hair, so texturing and hair are up to you. Google reports a membership-inference test, meaning a check that the model doesn't reproduce specific people from its training scans. It runs locally with no telemetry.
- **Diversity.** The model does not represent all gender identities or the full diversity of the global population. Validate it on your own target users before commercial use.
- **Not tested by the article writer.** The article checked the repo and model cards but did not run the code.

## See Also

- [LocAvatar](../ai-video-creation/locavatar.md): a real-time local AI avatar (数字人)
- [Motion2MixamoRig](motion2mixamorig.md): video motion retargeted onto rigged characters
- [Kimodo](kimodo.md): body motion generation
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Humanoit](humanoit.md): browser editor for whole characters (body, face, strand hair, pattern clothing), MCP-drivable
- [Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md): app-level digital-human projects
- [LangCore Live2D Studio](langcore-live2d-studio.md): 2.5D route: 47 AI-split layers, local ARKit-52 face tracking
- [RGB MoCap](rgb-mocap.md): local video → 3D motion with contact correction; retarget to Mixamo, VRM, PMX; Live Link

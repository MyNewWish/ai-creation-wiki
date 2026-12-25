# 目前最好的一款开源AI动辅工具：将视频中人物动作映射到3D人物模型上 (The best open-source AI motion tool so far: mapping motion from video onto 3D characters)

> Source: https://mp.weixin.qq.com/s/vHIAsYunykuYVSOZOtcMYw
> Collected: 2026-12-25
> Published: 2026-12-02 (WeChat account AI for Frontend)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Hands-on notes from one user.

## Facts the wiki cites

- RGB MoCap (toyxyz/toyxyz_RGBMocap) integrates ExMR, FlowHMR, GVHMR and other AI mocap models, supports Blender and UE5 Live Link, and has a native CLI. Ordinary RGB video in, editable 3D motion out locally, with foot and palm contact correction, retargeting to Mixamo FBX, VRM and PMX characters, export to FBX / BVH / VMD.
- The author's flow: upload a video, Find person, download models in Model Manager, Reconstruct 3D, then import a Mixamo-rigged character and retarget. Compared with exporting the default motion and mapping it with the Blender Auto-Rig add-on, which caused heavy mesh interpenetration, RGB MoCap kept limbs separate and feet stable.
- Windows tips: short English-only paths; use install.cmd then RGBMoCap.cmd; download only the weights you need in Model Manager; recent NVIDIA driver; set Resource Mode to Low Memory when VRAM is tight.
- On a Quadro P5000 16GB (Pascal): ExMR about 11GB normally, about 4GB in Low Memory, first choice; GVHMR about 5GB, fallback for low VRAM or compatibility errors; FlowHMR 10–15GB, heavy for old cards. Pascal cards can hit compatibility issues with newer PyTorch; switch model and enable Low Memory. 64GB system RAM helps.
- Mixamo: reconstruct, optionally Apply Correction, File → Import Character, right-click → Retarget to a source person, export. Reconstructed motion is stored in the project separately from characters, so you can retarget later without rerunning AI; up to 8 characters per project.
- Pitfall 1: "Unable to pack file ... not found" when importing an FBX that references missing external textures (common after converting with HI3D, Sparc3D or Tripo); fix by repacking or deleting missing textures in Blender and re-exporting a clean FBX with embedded textures.
- Pitfall 2: after retargeting, head faces backward and arms forward: rest pose or orientation mismatch; re-download a T-Pose With Skin Mixamo character, check it faces forward in Blender, rotate 180° on Z and Apply Rotation if needed; or rotate Hips 180° and bake.
- Recommended video: full body in frame, preferably a fixed camera. The author's view: the workflow will be to generate a character video with AI first, then extract the motion.

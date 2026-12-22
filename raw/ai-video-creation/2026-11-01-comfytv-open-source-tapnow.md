# 开源版TapNow来了！无限画布，完全免费！ (An open-source TapNow: infinite canvas, completely free)

> Source: https://mp.weixin.qq.com/s/OAOYzyDveu3wOMuopHJCTQ
> Collected: 2026-12-22
> Published: 2026-11-01 (WeChat account 动画大丸家)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- ComfyUI is more like node programming than a media creation tool: each shot attempt means downloading models, wiring nodes and running a whole workflow; red (failed) nodes are painful.
- ComfyTV by jtydhr88 is billed as an open-source TapNow; the same author made an "open-source Lovart" canvas the account covered earlier.
- It turns ComfyUI into a TapNow / LibTV-style infinite canvas where each operation is an independent node; you can re-run one node without running the whole workflow, and results pass downstream.
- Project-centric like LibTV: one project, one canvas, all outputs saved with full history.
- Ships local workflows such as LTX 2.3 and MiniMax H3; existing ComfyUI workflows can be imported and bound via a GUI. Built-in asset library (images, video, audio, 3D models), LUT and font libraries, @ references in prompts.
- About 190 nodes covering image generation, video editing, audio, music, panorama, 2D layers and 3D; over 130 video plus audio nodes. Video editing, effect, and speech-recognition subtitle nodes.
- Supports agent access and mounting skills for the connected agent.
- 2D layer editor with PSD import and export, a storyboard workbench, and a Director node that generates video shot by shot with shared reference characters for cross-shot consistency and timeline preview.
- Install: clone into ComfyUI custom_nodes and restart ComfyUI.
- Analogy: ComfyUI is the low layer (bricks laid one by one); ComfyTV nodes are prefabricated building parts, each hiding a full process. They are layers, not replacements, and can be mixed. If you mainly need fine sampler control or already have complex custom workflows, stay in ComfyUI; for repeated shot trials, multi-shot assembly, subtitles and simple grading, try ComfyTV.
- Caveat: generation nodes still need the relevant local models; ComfyTV is essentially a shell.

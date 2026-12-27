# 速:大神公开了小王子3D游戏AI完整构建流程 (Summary of the Little Prince 3D game AI workflow)

> Source: https://mp.weixin.qq.com/s/ZLQQ4X1fuR3KAdOYKy5nrQ
> Collected: 2026-12-27
> Published: 2026-10-16 (WeChat account momo子讲AI; image post with caption summarising the creator's tutorial)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption in English, keeping names and numbers. Images were not stored. It repeats the creator's tool split already covered by the Mushroom Research Blog source.

## Facts the wiki cites

- Pipeline: Fable 5.1 for the PRD, GPT Image 2.5 for scene and character references, Tripo for core 3D assets, Opus 5.5 for core code, Astra for iteration and bug fixes; tools: Blender, Unity, Auto-Rig Pro, Mixamo.
- Scene: generate one satisfying reference first, then other angles; have AI decide which assets go to Tripo (H3.1 recommended) and which to build directly in Blender/Unity; Opus 5.5 drives Blender and Unity to place props from the reference, reviewing from multiple camera angles and correcting differences step by step.
- Character: Image 2.5 T-pose four-view reference; Tripo Smart Mesh P2.0 for a controlled-face-count mesh; generate textures first and regenerate parts of the mesh locally if there are problems; Auto-Rig Pro auto-rigging tested with arm raises, leg bends and turns; Mixamo FBX clips adapted by Opus 5.5; arm IK controllers for the watering-can grip so fingers and can don't clip.
- Game link: littleprince.dev.

# 10万多个3D模型，连源码都给了！ (100K+ 3D models, with source code)

> Source: https://mp.weixin.qq.com/s/UBqLfx-SZP-F8mmowe8x0g
> Collected: 2026-12-27
> Published: 2026-12-24 (WeChat account 白泽软件开发; image post)

> **Note:** The post is the author's copyright and is not reproduced. It is an image post; this excerpt paraphrases its caption text in English, keeping names and numbers. Images were not stored.

## Facts the wiki cites

- Sandflow open-sourced Sand3D with 106,094 3D models in the first batch (furniture, appliances, mechanical parts), 10,456 of them with movable joints, each with Python modelling source.
- Test with the official front-loading washing machine: the author asked Codex to make the door one size bigger while keeping the handle 4 cm from the door edge. Codex changed one parameter, the door diameter from 48 cm to 52 cm, and regenerated in Blender. Measured: the handle moved outward 2 cm and the hinge on the other side also moved 2 cm; the handle centre stayed 4 cm from the door's outer edge.
- Why: in the code, the handle's distance from the door centre is written as door radius minus 4 cm. Measuring the original mesh gives 20 cm from the centre; copying that number would leave the handle 6 cm from the edge after the swap. With the rule, AI can make ten more sizes and keep the same relationship.
- Closing the original door from 92 degrees to 30 degrees rotated the frame, glass and handle together by 62 degrees; the body, the drum and the detergent drawer (pulled out 12 cm) did not move.
- Exporting both angles as GLB and reading them back: each file has 4 joints but 0 animation clips. Door direction and the maximum of 143 degrees are stored, but how the door moves when a player clicks has to be built in the game. URDF export also records that the drawer can pull out at most 20 cm.
- Quitting Blender raised an error; moving the cleanup step earlier fixed it, with identical results on retest.
- Browse models with Sand3D Explorer on Hugging Face; before commercial use, check each source asset's licence and attribution requirements.

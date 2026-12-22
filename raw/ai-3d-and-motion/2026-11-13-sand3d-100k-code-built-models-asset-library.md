# Sand3D 开源 10 万个代码生成的 3D 模型，AI 建模终于有了个素材库 (Sand3D open-sources 100,000 code-built 3D models)

> Source: https://mp.weixin.qq.com/s/WDbh6QXxJ3rvisAzEcRWqw
> Collected: 2026-12-22
> Published: 2026-11-13 (WeChat account Github开源项目)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Repository metadata below was looked up via GitHub search at collection.

## Facts the wiki cites

- Sand3D publicly released about 10 万 (100,000) 3D models built with code, aiming to make them a modeling resource library AI can call directly, not just a pile of model files.
- Objects are split into named parts; each part is a piece of Python code with dimensions as parameters. Example: a washing machine whose door, glass, handle, drum and drawer are defined separately; to make the door open, define a hinge joint and rotation range. Edges and faces can also be located by name.
- Of 106,094 models, 10,456 are articulated, containing about 3.6万 (36,000) joints.
- Caveat from the author: many models does not mean every one is usable for industrial production; fine mechanical structure, physical properties and simulation parameters still need validation.
- Formats: GLB, URDF, USD, OBJ, STL, covering web display, game engines, robot simulation and 3D printing.
- The data is also valuable for AI-modeling training. Recommended for AI coding, robot simulation and procedural modeling.
- GitHub metadata at collection (2026-12-22): Sandflow-ai/sand3d 2835 stars, Apache-2.0, created 2026-11-03; companion repos Sandflow-ai/comfyui-dust (144 stars, "images or text become an editable sand3d program, executed into a GLB") and Sandflow-ai/sandflow-evals (4 stars, "Evaluation harness for 3D code generation models").

# 不用学 Blender：3 个项目把「图变 3D」拆 (No Blender needed: three projects that split up "image to 3D")

> Source: https://mp.weixin.qq.com/s/bGMfUd1IHYVNdN19Jhd-7w
> Collected: 2026-12-24
> Published: 2026-11-21 (WeChat account 六叔记事; image post with caption)

> **Note:** The caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Model versions and VRAM figures are the post's and were not checked against the projects' own READMEs.

## Facts the wiki cites

- The hard first step in 3D is turning a product or character image into a usable model. Three GitHub projects split the job: TripoSR for fast rough models; TRELLIS for high-quality meshes; Hunyuan3D for shape plus texture in one pipeline.
- TripoSR: a 3D rough model in under 0.5 seconds on an A100; runs on 6GB of VRAM; back side and detail are mediocre, good only for previews.
- TRELLIS (Microsoft): image or text input; exports GLB with 1024 textures; suits game and e-commerce display; VRAM-hungry, 16GB minimum, and environment setup often gets stuck.
- Hunyuan3D-2 (Tencent): DiT first generates an untextured white model, then Paint adds textures; 6GB of VRAM for shape, 16GB for the textured result.
- Licences: TripoSR and TRELLIS are MIT; Hunyuan uses the Tencent community licence, so read the terms before commercial use. All three need an NVIDIA GPU; open source saves software cost, not GPU cost.
- Advice: start with one clean product photo on a white background, get one tool working, then use the others to improve quality. AI does the manual labour of modeling; it doesn't know what the object should look like.

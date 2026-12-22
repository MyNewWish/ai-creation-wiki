# 不到两天冲上2000 Star！AI把一张角色图拆成47层，做出会动的虚拟人 (2000 stars in under two days: AI splits one character sheet into 47 layers for a moving virtual character)

> Source: https://mp.weixin.qq.com/s/CFsi-x1qa-aSkT19Jfr65A
> Collected: 2026-12-22
> Published: 2026-12-11 (WeChat account 终将Ai行)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- LangCore Live2D Studio was created on December 9; by December 11 it had about 2000 GitHub stars.
- Traditional Live2D needs the character split into many parts (eye white, iris, pupil, highlight, lashes; lips and mouth shapes; bangs, side hair, back hair, accessories; head, body, arms, clothing; skirt and ribbons) with correct layer order.
- Nano Banana 3 assists the split: the sample character became 47 pixel-aligned RGBA layers; each eye 7 layers, the mouth 6 layers.
- Its own WebGL2 2.5D engine, not the closed Cubism SDK: 4×4 cubic Bézier surface deformation; Physics3 with 10 groups of coupled pendulums driving bangs, side hair, back hair, ahoge, mechanical cat ears, skirt and ribbons.
- Local face tracking with MediaPipe Face Landmarker and ARKit 52 parameters; microphone lip-sync; the face model is packaged offline; privacy mode hides the camera image and shows only the point cloud.
- Transparent desktop floating-pet mode in local development (always on top, click-through, drag, resize); desktop and mobile; Simplified and Traditional Chinese, English, Japanese, Korean.
- Online demo and full source. An Agent Skill named nb3-live2d-studio packages splitting, engine, physics, face tracking and deployment as a task spec for coding agents. Start: npm install, npm run dev.
- Not a one-click tool: source art quality, AI split results and later tuning affect the result.
- Code AGPL-3.0; sample art, split layers and demo assets CC BY-NC-ND 4.0, personal study and non-commercial demos only, not for paid products or commercial SaaS.

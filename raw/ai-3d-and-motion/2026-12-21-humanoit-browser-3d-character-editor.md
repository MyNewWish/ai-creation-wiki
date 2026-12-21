# 一个浏览器里，就能雕出一个完整的3D角色：Humanoit为何值得关注？

> Source: https://mp.weixin.qq.com/s/9dCIouK8g-9HX_hiURHBeA (WeChat article by 柳杉前端)
> Collected: 2026-12-21
> Published: 2026-12-21

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim.

## Facts

- Humanoit: open-source browser 3D character editor, MIT License, created and maintained by Avetis Zakharyan. Repo github.com/azakhary/humanoit; online editor humanoit.dev.
- One workbench for body and face shaping, hair grooming/tinting/trimming, garment patterns with cloth simulation, posing and animation preview, and export (GLB, OBJ, project files, measurement data).
- Shaping: pin height and change shoulders; move nose tip, cheeks, jaw by markers; Clay or Wireframe modes; expressions (smile, blink, gaze, open mouth); hand shape, knuckle width, nail detail; import front, side and back views to help fit the body.
- Hair is strands and locks, not a texture: built-in styles, edit strands and outline, Tint tool per lock, two-colour strands; some advanced features need Humanoit Companion with local resources.
- Clothing: add sweater, skirt etc. from a library; draw or adjust 2D patterns; sew panels; change colour and material; recheck fit after body changes; bake cloth and preview in motion.
- Runs in desktop Chrome or Edge. Humanoit Companion is a local program: prepares local resources, saves and manages projects, runs the optional cloth solver, some local 3D hair generation, voice and face tools, and an MCP connection for the editor. The article says even first use needs Companion.
- Exports table in the article: .humanoit editable project; GLB in current pose; GLB with selected animation clips; OBJ posed geometry; CSV of target values, actual values and slider ranges; PNG viewport screenshot; PNG face and body texture maps.
- Licence caution: original code, docs and some textures are MIT; not every character, hairstyle, garment or dependency asset may be used commercially; check the separate licence notes, especially hair, clothing and skin texture terms.
- Local run per the article: Node.js 22.12 or later; `npm ci`, `npm run dev`; open http://localhost:5848/editor; first launch downloads about 186 MB of front-end files plus character and tool packages as needed; run the Companion command, approve in the browser, choose a project folder. Scripts: `npm run test:public`, `npm test`, `npm run test:export`, `npm run build`, `npm run licenses:check`.
- The author integrated Humanoit into a 3D digital-human platform from an earlier Codex energy-station monitoring prototype.

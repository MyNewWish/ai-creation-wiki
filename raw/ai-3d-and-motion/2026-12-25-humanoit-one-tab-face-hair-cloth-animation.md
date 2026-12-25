# 数字人-开源3D数字人角色编辑器，一个浏览器标签页搞定捏脸梳发裁衣动画 (Open-source 3D character editor: face, hair, clothing and animation in one browser tab)

> Source: https://mp.weixin.qq.com/s/bcjOJNV8F_LijzJH2pntng
> Collected: 2026-12-25
> Published: 2026-12-25 (WeChat account Any技术)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Much of the article restates the Humanoit README and docs.

## Facts the wiki cites

- Humanoit by independent developer Avetis Zakharyan; repo created on GitHub 2026-12-15; by 2026-12-21 about 5,434 stars and 815 forks; the latest commit raised the editor and Companion to v1.2.0; JavaScript, MIT code, 17 open issues.
- It frames the project as unifying three pro workflows that were never seamless: body and face control (MetaHuman Creator), strand hair grooming (Ornatrix) and pattern-based clothing (Marvelous Designer).
- Scope: a character editor, not a full modelling suite; scene building, final rendering and engine integration are out of scope.
- Body: measurement-based parameters; recommended to fix Height in Params first, then adjust other proportions.
- Face: Shape / Sculpt with draggable Markers (Shift + drag for depth), or Precision → Points → Contour with named points such as "Upper cheek · L" and Mirror; Full / Clay / Wireframe display modes.
- Local smoothing brush (Surface smoothing / Precision → Smooth): default 12 mm brush at 40% strength, each stroke a separate Undo step; Restore, Clear local smoothing, Reset all smoothing; edits the neutral face and saves with the project.
- Hair: strand-based; Strands → Tint paints accent highlights with Radius and Strength.
- Clothing: 2D pattern editing, Material → Dye, Bake drape / Rebake; real-time cloth simulation exists only in the editor, export carries geometry and materials, not the simulator.
- Animation: Keep this frame holds a paused pose; Pose → Skeleton → Support locks pins hands, knees and feet to horizontal or vertical planes and the solver adjusts joint angles rather than stretching bones; Transfer pose copies pose controls to another body (Fit to this body), not face, finger shapes or clothing.
- Rigging: Build rig, with a Portable · 4 weights mode for standard Three.js playback; six exports: .humanoit project, rigged GLB, neutral animation-rig GLB, OBJ, measurements CSV, viewport PNG.
- Anime render pipeline: switch Realistic / Anime under Viewport settings → Advanced; illustrated face, shadow bands, line width, highlights, cloth texture; Anime face rig toggle; Anime templates; Body → Params → Local contours for back shoulder line, hands and feet.
- MCP: a loopback bridge between the tab and a local stdio process exposes about forty humanoit_* tools (for example humanoit_list_controls, humanoit_set_controls, humanoit_capture for three views), plus resources such as humanoit://guide; save carries expectedFile to avoid saving the wrong file. Permissions stay in the editor: Inspect only, or tick Allow editor control, revocable at any time.
- Companion serves a read-only exact-catalogue package service on 127.0.0.1:5868 that accepts no general file, command or project endpoints; cloth and hair solvers work only when authorised. It manages credentials and jobs for Google Nano Banana and Tripo, which are paid cloud services: inputs are sent to third parties and may cost money.
- Install options: online at humanoit.dev; local dev with Node.js 22.12+ and a private asset folder set in HUMANOIT_PREVIEW_HOME, then npm ci and npm run dev on localhost:5848; static build plus preview; or Docker via deploy/Dockerfile.web, which serves only the editor UI and still needs a separate character data source.

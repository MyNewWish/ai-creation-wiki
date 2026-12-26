# Humanoit: shape, groom and dress 3D characters in the browser

> Sources: azakhary/humanoit README, LICENSES.md, MCP guide and skill, collected 2026-12-21; 柳杉前端 (WeChat), 一个浏览器里，就能雕出一个完整的3D角色：Humanoit为何值得关注？, 2026-12-21; LLM AI Agent (WeChat), "Humanoit开源，浏览器里捏3D角色，布料不跟着GLB", 2026-12-21 (hands-on); AI for Frontend (WeChat), "从一张图到溪边娇羞美少女：开源 Humanoit…", 2026-12-22 (case study); 产品经理逛世界 (WeChat), "浏览器里做3D角色！Humanoit开源🔥", 2026-12-24; Any技术 (WeChat), "数字人-开源3D数字人角色编辑器，一个浏览器标签页搞定捏脸梳发裁衣动画", 2026-12-25
> Raw: [humanoit-readme](../../raw/ai-3d-and-motion/humanoit-readme.md); [2026-12-21-humanoit-browser-3d-character-editor](../../raw/ai-3d-and-motion/2026-12-21-humanoit-browser-3d-character-editor.md); [2026-12-21-humanoit-hands-on-glb-52-bones](../../raw/ai-3d-and-motion/2026-12-21-humanoit-hands-on-glb-52-bones.md); [2026-12-22-humanoit-photo-to-talking-digital-human](../../raw/ai-3d-and-motion/2026-12-22-humanoit-photo-to-talking-digital-human.md); [2026-12-24-humanoit-browser-3d-character-7k-stars](../../raw/ai-3d-and-motion/2026-12-24-humanoit-browser-3d-character-7k-stars.md); [2026-12-25-humanoit-one-tab-face-hair-cloth-animation](../../raw/ai-3d-and-motion/2026-12-25-humanoit-one-tab-face-hair-cloth-animation.md)
> Updated: 2026-12-26

## Overview

Humanoit is an open-source 3D character editor that runs in desktop Chrome or Edge. It is built on Three.js and was created by Avetis Zakharyan. The README puts it next to three well-known tools: body and face controls like **MetaHuman Creator**, strand grooming like **Ornatrix**, and pattern-based clothing like **Marvelous Designer**. Its pitch is "One character. One project. One editor." You can change a character's proportions and recheck how its clothes fit without moving files between apps.

Unlike most entries in this wiki, it is not a generator. Characters stay editable parameters and geometry rather than one-shot AI output. AI enters through an MCP bridge that lets an assistant drive the editor (below). Online editor: humanoit.dev.

## Three workflows in one tab

- **Body and face.**
  - Pin **Height** and change another measurement.
  - In **Face → Sculpt**, drag landmark markers such as the nose tip, and Shift-drag to change depth.
  - Check the result with expressions (smile, blink, gaze, open mouth), and inspect the surface in Clay or Wireframe mode.
  - Hands and feet have their own poses and measurements.
  - Front, side and back drawings can be imported to fit the body.
  - An **Anime** template has a stylised head and its own renderer.
- **Hair as strands, not a texture.**
  - Pick a style such as Shadow Blonde · Layered Waves, then edit its strands and locks.
  - The **Tint** brush paints a colour streak into a single lock.
  - Hair uses the AnyHair solver, plus curl maths adapted from GroomLab.
- **Clothing from patterns.**
  - Add garments from the library, such as a foldover sweater or a knife-pleated skirt.
  - Edit the 2D pattern panels, sew them together and dye the material.
  - Recheck the fit after body changes, then bake the cloth and preview it while the character moves.
  - Cloth simulation runs in Companion (below).
- **Measure and animate.** A **Measure** tool shows guide lines such as wrist to fingertip. **Animation → Library** plays clips such as Idle, and **Keep this frame** lets you keep a frame as the pose to edit.

## Export

| Export | Result |
|---|---|
| Editable project | `.humanoit` file with wardrobe and settings |
| Rigged model | GLB in the current pose with the visible wardrobe |
| Animation rig | neutral GLB with the clips chosen in Pose → Rigging |
| Surface model | OBJ of the posed geometry |
| Measurements | CSV of targets, fitted values and slider bounds |
| Viewport image | PNG of the current camera |
| Material maps | face and body PNGs (editor guide) |

GLB output can go on to a game engine, Three.js, Blender or Unreal.

### What the exports carry (hands-on, second source)

A second article ran the local browser preview (not Companion) and read the export dialog closely:

- **Game GLB:** neutral **A-pose, 52 Mixamo bones, 51 facial blendshapes**, at most 4 skin weights per vertex. To keep the pose you set, use the rigged-model export instead.
- **Cloth does not travel.** The dialog says visible clothing goes into the GLB, but real-time cloth simulation stays in Humanoit. Folds and drape are not in the file.
- Textures export at 2048 px. Native state is saved as `.body` and `.face.json`. Face maps cover base colour, normal, roughness, cavity and occlusion on UV tiles 1001 and 1002.
- Legacy template export is unavailable; use the surface model for OBJ.

**Other observations:**

- The left column has 12 sections.
- There are 11 pose presets, from A-pose and T-pose to Contrapposto and Kawaii. Posing recomputes measurements: Contrapposto moved the height readout from 168.8 cm to 167.6 cm.
- The default Idle clip is 45.30 s at 30 fps, with contact data (Sole samples 886/886, Finger contacts 8).
- The default outfit is two Cotton jersey layers, with Ease, Clearance and Peak stretch readouts.
- The UI can switch to **简体中文** in Settings. The main panels are translated; Companion, MCP and some pro tools stay in English.
- Settings lists **Nano Banana and Tripo** integrations, which send requests to Google or Tripo when enabled. The Companion-carried MCP bridge has three permissions: edit control, viewport capture and project file access.

### Versions 1.1–1.2 and a photo-to-talking-character case (third source)

A third article, from a team that builds real-time talking digital humans, adds version notes. These are the article's claims and were not checked against the repo:

- **1.1:** the feet gained full anatomy (muscles, fat and tendons), and the hands got matching detail. That matters for skin deformation in close-ups.
- **1.2:**
  - adds **LLM Skills** (face, hair, clothing, hands and feet, fitting) and an **automated wizard** for matching a reference photo, so agents operate the editor step by step over MCP instead of guessing parameters;
  - starts faster, with no large up-front download.
- **Cost.** The optional high-fidelity flow calls Gemini and Tripo3D and takes about one to two hours per character, at roughly 1 US dollar. A free basic flow comes first.
- **Suggested stage order:** shape, features, hair, clothing, materials, compare and correct, then an export check (face count, bones, animation compatibility).

The case study made a character from a reference photo:

1. shape, hair, and detailed hands and feet;
2. pattern-made clothes that refit after body changes;
3. a rigged pose (sitting by a stream, kicking the water). Its motion came from a Seedance 2.5 video handed to GPT;
4. a **rigged, animated GLB** fed into the team's existing real-time dialogue system with lip-sync and voice.

Its verdict: not a replacement for every pro tool, but body, hair, clothing and animation are finally in one tab that agents can work in.

**Growth and a caveat (fourth source).** A short WeChat post published on collection day counted 7.3k Stars / 1.1k Forks; GitHub showed 7485 stars and 1100 forks the same day. It repeats the feature set above and adds one sensible caveat: the browser editor is built for fast interaction and an integrated pipeline. Extreme-precision cloth simulation or heavy film rendering still needs local compute, through the Companion, plus a check in the target engine.

## Companion and MCP

**Humanoit Companion** is a local program for Mac and Windows. The browser stays light, and Companion does the heavier work:

- installs character packages;
- manages project folders;
- runs the optional cloth solver, local hair generation, and voice and face tools;
- hosts a bundled **MCP server**.

You pair an AI client with the open tab using a one-time code. With permission, the assistant can then fit a character, design editable hair and create garments in the active project. The tab checks every input and enforces control, capture and project permissions.

The bundled skill (`mcp/SKILL.md`) has these rules:

- call `humanoit_inspect` before editing;
- run one operation at a time and verify the result;
- save or export only when explicitly asked;
- never use browser scripting or file edits to get around the editor's permissions.

The repo also ships a set of `skills/` for body, face, hair, clothing, fitting, anime, stylisation and Tripo. Companion sends explicit AI requests to Google or Tripo.

## Editor details worth knowing

From a fifth source, a hands-on walkthrough. It reports about 5,434 stars and 815 forks by 2026-12-21, and the latest commit bumped the editor and Companion to v1.2.0.

- **Fix Height first.** Body parameters are measurement-based. Set Height in Params, then the other proportions, so the figure doesn't drift.
- **Two face routes.** Artist-style Shape / Sculpt with draggable markers, or Precision → Points with named points such as "Upper cheek · L" and Mirror on. Clay and Wireframe views help check edits.
- **Local smoothing, not a rebuild.** The smoothing brush defaults to 12 mm at 40% strength, and each stroke is its own Undo step.
- **Posing tools:**
  - **Support locks** pin hands, knees and feet to a plane, and the solver bends joints instead of stretching bones.
  - **Transfer pose** copies the pose controls to another body, but not the face, fingers or clothes.
  - **Build rig** has a Portable · 4 weights mode for standard Three.js playback.
- **Anime pipeline.** Switch Realistic / Anime under Viewport settings → Advanced. You get shadow bands, line width and an illustrated face rig, and Local contours to tune the back shoulder line, hands and feet.
- **About forty MCP tools,** such as `humanoit_list_controls`, `humanoit_set_controls` and `humanoit_capture` for three views. Saves carry `expectedFile` so an agent can't save over the wrong project. The tab grants **Inspect only** or **Allow editor control**, revocable at any time.
- **Companion's local surface is narrow.** It runs a read-only exact-catalogue package service on 127.0.0.1:5868 with no general file, command or project endpoints. Cloth and hair solvers run only when authorised. Nano Banana and Tripo are paid cloud services, so your inputs leave the machine when you use them.
- **Cloth simulation stays in the editor.** Exports carry geometry and materials, not the simulator.
- **Self-hosting:** `deploy/Dockerfile.web` serves only the editor UI and still needs a separate character data source.
- **Scope:** it's a character editor. Scene building, final rendering and engine integration are out of scope.

## Run locally

You need Node 22.12 or newer. Then:

1. Run `npm ci`.
2. Run `npm run dev`.
3. Open localhost:5848.

Development scripts include `npm run test:public` (no character files needed), `npm test`, `npm run test:export` and `npm run licenses:check`.

**Where the two sources disagree:**

| Point | Article | README |
|---|---|---|
| First-use download | about 186 MB of front-end files | about 83 MB of character data |
| Companion | needed even on first use | the local preview opens the Petite body without Companion; native tools such as cloth simulation still need it |
| Extra setup for the preview | not mentioned | a prepared private asset directory, set in `HUMANOIT_PREVIEW_HOME` |

The second, hands-on article sides with the README: the dev server exits without the private asset directory (which needs `PrivateAssets/CharacterRuntime`, `Materials` and `Library`), and first use downloads about 83 MB.

The MCP guide tells you to open `/editor` and run the Companion command. The article follows that guide.

## Licence: the code is MIT, most assets are not

The MIT licence covers the original code, the docs, the editor and Companion, and three Soft Porcelain skin texture maps. **Models, data, artwork and media are excluded.** Check each component before shipping an export:

- character models, rig data and textures fall under **Unreal Engine publisher terms** and the OpenRigLogic licence, and MetaHuman Speech models under their own agreement;
- Momentum Human Rig and pose data use Apache 2.0, with a Meta notice;
- SAFE-Hair photo-to-hair generation is limited to **internal noncommercial research**;
- cloth baking goes through a separately installed GPL-3.0-or-later Blender integration;
- one stocking detail package is third-party material, with distribution pending review;
- After Hours fabric detail maps have no redistribution permission (second article).

For game or commercial use, the safe parts are the editor itself and your own MIT assets. Treat exported characters as carrying the terms of whatever packages built them.

## See Also

- [GNM](gnm.md): a parametric 3D head with expression blendshapes, Apache-2.0 including weights
- [Motion2MixamoRig](motion2mixamorig.md)
- [Kimodo](kimodo.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [ArtCraft](../ai-video-creation/artcraft.md): 17 agent-drivable native Rust apps, incl. TextureCraft and MaterialCraft
- [LangCore Live2D Studio](langcore-live2d-studio.md): browser 2.5D avatar rig from one anime sheet
- [Five open-source digital humans](../ai-video-creation/open-source-digital-humans.md): the real-time dialogue layer a Humanoit GLB can plug into
- [Rigby2D](rigby2d.md): open-source 2D skeletal animation editor (Spine alternative) with AutoRig and an optional MCP server
- [YI Pose Reference](yi-pose-reference-library.md): 4385 faceless pose images plus copyable pose descriptions for AI image generation
- [RGB MoCap](rgb-mocap.md): local video → 3D motion with contact correction; retarget to Mixamo, VRM, PMX; Live Link
- [Open-source Skydive alternatives](../ai-coding-agents/skydive-open-source-alternatives.md): the 逛逛GitHub roundup that also featured Humanoit

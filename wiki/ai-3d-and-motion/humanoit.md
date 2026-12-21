# Humanoit: shape, groom and dress 3D characters in the browser

> Sources: azakhary/humanoit README, LICENSES.md, MCP guide and skill, collected 2026-12-21; 柳杉前端 (WeChat), 一个浏览器里，就能雕出一个完整的3D角色：Humanoit为何值得关注？, 2026-12-21
> Raw: [humanoit-readme](../../raw/ai-3d-and-motion/humanoit-readme.md); [2026-12-21-humanoit-browser-3d-character-editor](../../raw/ai-3d-and-motion/2026-12-21-humanoit-browser-3d-character-editor.md)
> Updated: 2026-12-21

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

The MCP guide tells you to open `/editor` and run the Companion command. The article follows that guide.

## Licence: the code is MIT, most assets are not

The MIT licence covers the original code, the docs, the editor and Companion, and three Soft Porcelain skin texture maps. **Models, data, artwork and media are excluded.** Check each component before shipping an export:

- character models, rig data and textures fall under **Unreal Engine publisher terms** and the OpenRigLogic licence, and MetaHuman Speech models under their own agreement;
- Momentum Human Rig and pose data use Apache 2.0, with a Meta notice;
- SAFE-Hair photo-to-hair generation is limited to **internal noncommercial research**;
- cloth baking goes through a separately installed GPL-3.0-or-later Blender integration;
- one stocking detail package is third-party material, with distribution pending review.

For game or commercial use, the safe parts are the editor itself and your own MIT assets. Treat exported characters as carrying the terms of whatever packages built them.

## See Also

- [GNM](gnm.md): a parametric 3D head with expression blendshapes, Apache-2.0 including weights
- [Motion2MixamoRig](motion2mixamorig.md)
- [Kimodo](kimodo.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [ArtCraft](../ai-video-creation/artcraft.md): 17 agent-drivable native Rust apps, incl. TextureCraft and MaterialCraft

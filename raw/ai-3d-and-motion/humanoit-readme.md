# Humanoit README

> Source: https://github.com/azakhary/humanoit (README.md at commit 7c9c8984a696cb7cc65d9bc0a5bf421b79cc6da4, 2026-12-21)
> Collected: 2026-12-21
> Published: unknown

> **Note:** MIT-licensed README, snapshot with images, badges and the donation section removed. Licence notes summarised from LICENSES.md, docs/browser-and-mcp.md and mcp/SKILL.md at the same commit are appended below.

<h1 align="center">Humanoit</h1>

<p align="center">Shape, dress and animate 3D characters in your browser.</p>

[![A character’s eyes follow the cursor in Humanoit’s eye motion editor](docs/images/eye-motion.webp)][demo]

<div align="center">

**[▶ Watch the full demo (1:16)][demo]** · [Open the editor](https://humanoit.dev/)


## Three creative workflows. One browser tab.

Think of the body and face controls in **MetaHuman Creator**, the strand grooming tools in **Ornatrix** and the pattern-based clothing design in **Marvelous Designer**. Humanoit brings these workflows together in one open-source 3D editor.

Sculpt a smile. Comb and trim individual locks of hair. Draw a 2D pattern, sew the panels together and simulate how the fabric drapes. Then change the character’s proportions and check the fit again without moving files between apps.

**One character. One project. One editor.**


The local browser preview opens Petite in desktop Chrome or Edge without Companion. You choose where to save your projects. Native tools such as [cloth simulation](docs/companion.md#optional-models-and-solvers) still use Companion.

## Run locally

Use **Node.js 22.12 or newer**. This preview needs a [prepared private asset directory](docs/packages.md#browser-preview). Set `HUMANOIT_PREVIEW_HOME` in the ignored `.env.local` file to its absolute path. From the repository root, run

```sh
npm ci
npm run dev
```

Open [localhost:5848](http://localhost:5848/) and choose **New Project**. The browser downloads about 83 MB of character data on first use. Choose a Projects folder from **Open** or **Save As**.

[First launch and troubleshooting](docs/editor.md#first-launch) · [System requirements](docs/packages.md#what-a-new-computer-still-needs) · [What runs locally](docs/companion.md#what-runs-where)

## Your first character

Start a new **Petite** project. In **Body → Params**, pin **Height** and adjust another measurement. Press <kbd>F</kbd> to frame the body, then hold <kbd>Alt</kbd> and drag to orbit. Each image below opens at full size.

For a stylized character, choose **Explore Templates → Anime**. The [illustrated character guide](docs/editor.md#start-with-anime) covers applying the body and face separately, fitting a drawing set and changing the renderer.

<table>
<tr>
<td width="50%" valign="top">
<b>01 · Sculpt the face</b>
<p>In <b>Face → Sculpt</b>, turn on <b>Markers</b>. Drag the nose tip, then hold <kbd>Shift</kbd> and drag to change its depth. Try <b>Expression → Smile</b> to check the result.</p>
</td>
<td width="50%" valign="top">
<b>02 · Groom the hair</b>
<p>Choose <b>Shadow Blonde · Layered Waves</b> in <b>Hair → Hairstyle</b>. Open <b>Edit hairstyle → Edit</b>, select <b>Strands → Tint</b> and choose an accent color. Click a lock to add a streak.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b>03 · Edit a garment pattern</b>
<p>In <b>Clothing → Library</b>, add the <b>Foldover sweater</b> and <b>Knife-pleated skirt</b>. In <b>Outfit</b>, select the skirt and open <b>Pattern</b> to edit the panels. Select the sweater to <a href="docs/images/clothing.webp">change its color</a> under <b>Material → Dye</b>.</p>
</td>
<td width="50%" valign="top">
<b>04 · Check the proportions</b>
<p>Choose <b>Hands → Pose → Fan</b>. In <b>Measure</b>, select <b>Wrist to tip · chain</b> and turn on <b>Show guide</b>. Switch to <b>Wireframe</b> to see where the measurement runs.</p>
</td>
</tr>
</table>

To see your character move, open **Animation → Library** and play **Idle**. Pause and choose **Keep this frame** to keep editing the pose, or press <kbd>Esc</kbd> to restore the original pose.

## Save and export

Save the editable project first. Then choose **Export** in the top bar.

| Choose | Result |
| --- | --- |
| Editable project | A `.humanoit` file you can reopen with the wardrobe and character settings intact |
| Rigged model | A GLB in the current pose with the visible wardrobe |
| Animation rig | A neutral GLB with clips selected in **Pose → Rigging** |
| Surface model | An OBJ of the posed geometry |
| Measurements | A CSV of targets, fitted values and slider bounds |
| Viewport image | A PNG from the current camera |

See the [editor guide](docs/editor.md) for shortcuts, cloth previews, texture maps and rig setup. Check the [terms for the assets you use](LICENSES.md) before sharing a project or export.

## Development

- **Test without character files** with `npm run test:public`. Run `npm test` for the full suite with local packages.
- **Explore the code** in the [editor](src/app/), [hair tools](src/hair-studio/), [clothing tools](src/clothing/), [Companion](companion/) and [package catalog](services/package-catalog.mjs).
- **Find or move local files.** Everything Companion installs or downloads stays in `~/Humanoit`, or in `HUMANOIT_HOME` if set. Projects and provider keys keep their own locations. See [where Companion keeps files](docs/companion.md#where-companion-keeps-files).
- **Host the editor or connect an assistant** using the [browser and MCP guide](docs/browser-and-mcp.md). The [Companion guide](docs/companion.md) covers native tools and hardware support.
- **Report a bug or send a change** using the [contribution guide](CONTRIBUTING.md). Please [report security issues privately](SECURITY.md).

## License and credits

Created and maintained by [Avetis Zakharyan](AUTHORS). Humanoit’s original code, documentation and three Soft Porcelain v1 texture maps use the [MIT License](LICENSE). Keep the copyright and permission notices in copies or substantial portions of the software or maps. A visible credit such as “Based on Humanoit by Avetis Zakharyan” is welcome and optional.

[Third-party components and assets](LICENSES.md) have their own terms. The editor lists them under **About Humanoit → Licenses and credits**.

---

## Appended notes (paraphrased from other files at the same commit)

- LICENSES.md: MIT covers original code and documentation, the editor and Companion, and the three Soft Porcelain v1 texture maps. Except those maps, the grant excludes models, data, artwork and media, third-party material and material pending rights review.
- Character models, rig data, textures and private DNA migration records fall under Unreal Engine publisher terms and the OpenRigLogic license; MetaHuman Speech models need the agreement shipped with the speech package.
- Momentum Human Rig, pose data and studio maps: Apache 2.0 with a Meta notice.
- Photo hair generation with SAFE-Hair: model and reference data licences limit it to internal noncommercial research.
- Cloth baking uses a separately installed NeDO Blender integration under GPL-3.0-or-later; NeDO-Metal is Apache 2.0; optional CUDA path uses user-installed PyTorch.
- A local Stocking detail package adapted from Sakura Rabbit's project is third-party material, distribution pending review.
- Hair: AnyHair solver (Apache 2.0, DSH Studio notice); curl maths adapted from GroomLab (Apache 2.0).
- docs/browser-and-mcp.md: Companion (Mac and Windows) provides native services and a bundled MCP server; after pairing with a one-time code an assistant can fit a character, design editable hair and create garments in the active project; the tab validates inputs and enforces control, capture and project permissions. Companion sends explicit AI requests to Google or Tripo. Local try-out: Node 22.12+, `npm ci`, `npm run dev`, open localhost:5848/editor in desktop Chrome or Edge, run the copied Companion command, approve the origin.
- mcp/SKILL.md tools include `humanoit_pair`, `humanoit_inspect`, `humanoit_open_panel`, `humanoit_set_hair_color`, `humanoit_set_garment_color`; save or export only on explicit request.
- Repository `skills/` folder: humanoit-anime, -body, -clothing, -face, -feet, -fitting, -hair, -hands, -smoothing, -stylization, -tripo, -wizard.

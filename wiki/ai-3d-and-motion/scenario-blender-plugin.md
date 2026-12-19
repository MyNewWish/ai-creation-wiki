# Scenario for Blender (scenario-labs/blender-plugin)

> Sources: Scenario Inc., blender-plugin GitHub README and known-limitations doc, collected 2026-12-19; 开源星探, 1.5K Star！把整个 AI 工作室塞进 Blender, 2026-12-02
> Raw: [scenario-blender-plugin-readme](../../raw/ai-3d-and-motion/scenario-blender-plugin-readme.md); [2026-12-02-scenario-blender-plugin-ai-studio-in-blender](../../raw/ai-3d-and-motion/2026-12-02-scenario-blender-plugin-ai-studio-in-blender.md)
> Updated: 2026-12-19

## Overview

Scenario for Blender is an **experimental** Blender 5.0+ extension from Scenario Inc., a company that has made generative AI tools for games since 2021. It puts Scenario's cloud generation directly into the viewport:
- images, video, 3D meshes and PBR materials;
- audio;
- 360°/HDRI environments.

It adds a local MCP server so coding agents can operate the open scene. The WeChat article reported 1.5K Star.

The article opens with a demo video. An agent (Claude Opus 5.5) worked in Blender 5.2 on a Mac for 84 分钟 with no human input, covering modelling, materials, lighting, rendering and audio. It produced a deep-sea station short called 「Hadal」. The demo is not documented in the repo.

**It is open-source code for a paid service.** The extension is GPL-3.0-or-later (its agent skills are MIT), but every generation runs on Scenario's servers:
- it needs a Scenario account and internet access;
- generations and prompt helpers spend Creative Units, with a cost estimate shown before each Generate.

For the same reason it is distributed from Scenario's own extension repository, not extensions.blender.org. Blender's store restricts add-ons that depend on external accounts or payment.

## What it does

- **Scene-aware generation:**
  - **Render Image** captures the current view, with its lighting, materials and camera, and restyles it with a look reference.
  - **Render Video** uses timeline captures, a camera path planner and style references, so the AI video follows your blocked-out camera move.
  - **Video** can also start from a scene playblast.
- **Blockout:**
  - turns a scene description or a reference image into colour-coded greybox primitives in a Blockout collection;
  - has four densities (Simple, Medium, Advanced, Expert);
  - the article's example is an abandoned subway station with six platforms and two tracks.
- **3D:** generates meshes from text, a reference or multi-view images. It also runs edit tasks on a selected mesh and applies saved edits back.
- **Materials:** Scenario's PATINA models produce PBR sets (base color, normal, roughness, metalness, height), applied explicitly to a chosen material slot. Variants:
  - text to material;
  - photo to maps;
  - extracting one material from a mixed photo;
  - a single seamless texture.
- **Audio:** speech, music and SFX go straight into the Sequencer.
- **Environment:** 360 panoramas and HDRIs with upscaling, applied to the World.
- **Film tasks:** a JSON recipe becomes shots, a timeline, a review scene and an exported video.

## Agents (MCP)

- **The local server.** `scenario-blender` listens at `http://127.0.0.1:9876/mcp` by default. One-click Connect buttons cover Claude Code, Codex, Cursor and Claude Desktop. It can also run headless: `blender --background scene.blend --command scenario_blender`.
- **Agent access:**
  - agents can read the scene, select objects, capture, render and plan cameras;
  - they can request paid generations on your account;
  - arbitrary Python execution is a separate opt-in, off by default.
- **Security caveat:** the local server needs no credential, so any program on the computer can connect to it.
- **Extras:**
  - an MIT `scenario-blender` skill (`npx skills add scenario-labs/blender-plugin --skill scenario-blender`) teaches agents the tools, quotes and approvals;
  - a hosted mcp.scenario.com server covers platform-level work without Blender.

## Caveats

- **Experimental status.** The known-limitations doc says no paid or live acceptance is implied, and that headless tests do not prove live generation. Example: a dry run priced a Seedance 2.0 Fast first frame together with a scene clip, but the service then rejected that combination.
- **Data leaves the machine.** Prompts go to Scenario's API for live cost previews even before you press Generate. References, scene captures and exported meshes are uploaded too.
- **No offline mode.** Compared with [Blender Skills](blender-skills.md) or [Sculta](sculta.md), you gain integrated generation but lose offline, free operation.

## See Also

- [Blender Skills](blender-skills.md), agent skills that drive Blender directly
- [Code Any Shape](code-any-shape.md), image or mesh to editable Blender code
- [Sculta](sculta.md), a headless modeling engine for agents
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)

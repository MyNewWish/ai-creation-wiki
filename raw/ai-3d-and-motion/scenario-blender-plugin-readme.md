# Scenario for Blender (scenario-labs/blender-plugin) — README excerpt

> Source: https://github.com/scenario-labs/blender-plugin (README.md and docs/KNOWN_LIMITATIONS.md at commit 18875b6b91d595aac491f9f1cc2556b7c8501e9e, committed 2026-12-14)
> Collected: 2026-12-19
> Published: Unknown

> **Note:** First-party extension code is GPL-3.0-or-later (copyleft), so this file keeps an excerpt of facts, paraphrased, with names and numbers verbatim. The bundled agent skills in `skills/` are MIT. Star count not collected.

## Facts

- Marked **Experimental**. Brings Scenario image, video, 3D, PBR material, audio and 360 environment generation into Blender; uses scene captures and selected meshes as inputs; Blockout turns a written scene description into a greybox layout. Access through a compact composer, sidebar, expanded Studio view and a local MCP server. Python extension with pinned SDK dependency wheels.
- Requirements: Blender 5.0 or later; a Scenario account with API access (browser sign-in or API key and secret); internet access with Blender's Allow Online Access on. Generations and prompt helpers consume Creative Units (CU); an estimate is shown before Generate.
- Distributed from Scenario's own extension repository (https://blender.scenario.com/repo/index.json) or release ZIPs, not extensions.blender.org, because Blender Extensions terms restrict extensions that depend on external registration, keys or payments.
- Features: Image (text or reference); Video (prompts, images or scene playblasts); 3D (generate meshes, provider edit tasks on a selected mesh, apply a saved edit back); Materials (saved PBR texture sets applied explicitly to a chosen mesh material slot); Audio (speech, music, SFX into the sequencer); Render Image (scene capture plus look references); Render Video (timeline captures, camera path planner, style references); Blockout; Environment (360 panoramas, HDRIs, upscales applied to the World); prompt tools and model picker (helpers can spend credits); floating composer; Generations; expanded Studio view (Library assets); Film tasks (a JSON recipe becomes shots, a timeline, a review scene and an exported video).
- Agents (MCP): local `scenario-blender` server, default `http://127.0.0.1:9876/mcp`, with Connect buttons for Claude Code, Codex, Cursor or Claude Desktop. It needs no credential, so any program on the computer can connect; connected agents can read the scene and request paid work using your account. Arbitrary Python execution is a separate opt-in permission, disabled by default. Headless entry: `blender --background scene.blend --command scenario_blender`. A hosted mcp.scenario.com server covers platform-wide collections, training, workflows and usage. An installable `scenario-blender` agent skill teaches the server's tools, quotes and approvals.
- What leaves the machine: cost previews send prompts and parameters to api.cloud.scenario.com while you edit; uploads send files, scene captures or exported meshes; anonymous usage data is off by default.
- Native CI covers Blender 5.0.1, 5.1.2 and 5.2.3 on Linux and Windows.
- Sibling integrations: Scenario for Unity (MIT); Scenario skills for agents (MIT). The Blender extension is GPL because add-ons importing bpy must be GPL-compatible.
- Known limitations doc: distinguishes inspected code limits from unverified service behaviour; states that no paid or live acceptance is implied, and that synthetic probes and passing headless tests do not establish live generation or full render-lane desktop acceptance. Example: a Seedance 2.0 Fast first frame sent with a scene clip was priced by a dry run but failed at the service because image and reference videos cannot be combined (failed jobs are reimbursed).

# Blender AI 建模免费开源方案：94 个技能，给独立开发者一支随叫随到的美术团队 (A free open-source Blender AI modeling setup: 94 skills, an on-call art team for indie devs)

> Source: https://mp.weixin.qq.com/s/SXjPaf1LlqL49gDxJrJuAQ
> Collected: 2026-12-23
> Published: 2026-11-18 (WeChat account 晚风逐云开)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. GitHub metadata at collection (2026-12-23): arjun988/blender-skills 9195 stars, MIT, created 2026-07-05, last push 2026-12-10.

## Facts the wiki cites

- Framing: for indie games, code is no longer the bottleneck; art is (hero models, environment kits, rigging and animation).
- arjun988/blender-skills: 94 professional skills; 830+ stars at the time; MIT, free for commercial use; created in July; installed directly from GitHub; supports Cursor, Claude Code, Kiro and Codex; homepage slogan "Your Senior Technical Art Team".
- Categories per the article: modeling 9 (general, hard-surface, props, vehicles, environment, vegetation, character, creature, character prototype); production 8 (sculpting, retopology, UV, materials, textures, hair grooming, cloth simulation, look development); technical 9 (geometry nodes, lighting, camera, rendering, compositing, animation, rigging, VFX, physics); pipeline 11 (procedural modeling, scene assembly, asset optimisation, LOD, collision, and separate Unity, Unreal and Godot export skills).
- Engine exports are three separate skills because axis conventions, material rules and collision naming differ per engine: the difference between game-ready and looks-fine-but-doesn't-run.
- blender-director routes requests: sci-fi rifle for Unreal at 3000 triangles, realistic PBR → hard-surface → UV → materials → optimisation → export; a Silent Hill-like modular horror corridor → horror style → environment art → lighting → export; retopologise a creature sculpt to a 15,000 (1.5万) face budget → retopology → UV → textures → rigging.
- Built-in workflows: a game character pipeline of nine stages from sculpt to rig and animation; horror environments; modular kits; reference-image matching.
- It executes inside Blender through Blender MCP rather than handing back scripts. Setup in four steps: install uv → install the BlenderMCP add-on → click connect in the Blender sidebar → restart your AI tool.
- Reference-image matching: analyse composition, match the camera, build geometry in tiers, materials, lighting, then a screenshot comparison loop against the reference until it matches.
- Production standards: naming conventions SM_ for meshes, MAT_ for materials, UCX_ for collision; per-asset-type polygon budget tables (targets such as 3000 and 15000 faces); asset optimisation and a QA checklist as a mandatory gate before export.
- Style library: beyond lowpoly, pixel, hand-painted, voxel and realistic, a dozen more including comic, noir, HD-2D, 8-bit / 16-bit retro and stop-motion look; a horror pack of 8 sub-genres (cosmic eldritch, body horror, analog found footage, liminal space, folk horror, dream weirdcore, among others).
- Genre direction for 13 game genres (RPG, survival, stealth, puzzle platformer, metroidvania, soulslike, strategy sim, casual card, open world…), each with readability rules (e.g. fog gates as landmarks in soulslike levels; colour to guide the eye in puzzle platformers). A console-era pack: PS1 to PS5 looks, CRT scanlines, VHS noise, film grain.
- Caveats: mesh detail on complex assets still needs human review; real execution quality depends heavily on Blender MCP; more professional requests give better results; the marketplace review hasn't passed, so updates are pulled manually from GitHub.
- Claude Code install: git clone the repo and copy .claude/skills into your project's .claude/skills.

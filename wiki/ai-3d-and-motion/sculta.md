# Sculta (wrong-nebula)

> Sources: wrong-nebula, sculta GitHub README, collected 2026-12-13; AIGitHub (WeChat), "专为AI agent开源的3D建模引擎Forma", 2026-12-07; 极客AI开源圈 (WeChat), "7天狂揽1.4 万星，登顶Rust榜：3D 建模引擎，在Github上杀疯了。", 2026-12-13; IT开发者生活 (WeChat), "一周狂揽近2万星，这10个AI项目值得收藏", 2026-12-16
> Raw: [sculta-readme](../../raw/ai-3d-and-motion/sculta-readme.md); [2026-12-07-forma-3d-modeling-engine-for-ai-agents](../../raw/ai-3d-and-motion/2026-12-07-forma-3d-modeling-engine-for-ai-agents.md); [2026-12-13-sculta-rust-3d-modeling-engine-14k-stars-7-days](../../raw/ai-3d-and-motion/2026-12-13-sculta-rust-3d-modeling-engine-14k-stars-7-days.md); [2026-12-16-github-top-10-fastest-rising-ai-projects](../../raw/ai-industry/2026-12-16-github-top-10-fastest-rising-ai-projects.md)
> Updated: 2026-12-22

## Overview

Sculta (wrong-nebula/sculta, GPL-3.0-or-later) is a pure-Rust, headless 3D polyhedral modeling engine built for AI agents. It comes as a CLI, a WebAssembly build and an MCP server. It aims to replace headless Blender (`bpy` scripting) for agent-driven mesh modeling, booleans and preview renders. The native binary is ~1.7 MB and the WASM build ~0.8 MB, against the 953 MB the README gives for the Blender stack.

> **Status: Disputed**
> A later WeChat article by 极客AI开源圈 (2026-12-13) gives a "1.2MB 原生二进制" (1.2MB native binary). The README collected 2026-12-13 says ~1.7–1.8 MB native. The README is the primary source; the article's figure may reflect a different build or be a slip.
 Agents write a compact declarative pipe language, `Sculta-Pipe` (`box | bevel | shell | cut`), instead of Python. All figures below are the project's own claims.

**Formerly Forma.** A WeChat article by AIGitHub covers the same project as **Forma** (`wrong-nebula/forma`, language `Forma-Pipe`) with the same size and benchmark figures. That repo URL now serves the Sculta README unchanged (checked when the article was ingested), so Forma is the earlier name. The article reports "11.7K星" (stars) at the time; creation date was not collected. A second article (极客AI开源圈, 2026-12-13) headlines "7天狂揽1.4 万星，登顶Rust榜": 1.4 万 stars in 7 days and top of the Rust trending list. It warns that early tutorials still say Forma, whose commands and package names no longer match; the npm package to use is `sculta-3d`.

**Licence may change.** That article says the author is working to move from GPL-3.0 to MIT/Apache-2.0, but the LICENSE file had not changed yet. Until it does, GPL-3.0's copyleft applies: distributing changes, or building closed-source SaaS on modified code, means opening that code.

## How it works

> **Status: Disputed**
> The Forma article calls it a "无头 B-rep 3D 建模引擎" (headless B-rep modeling engine) built on "B-rep 边界表示 + CSG 布尔运算". The Sculta README describes a "headless 3D polyhedral modeling engine" with a "Double-precision polyhedral mesh kernel" and analytic B-Rep only in its `.step` export. The README is the primary source; treat "B-rep engine" as the article's simplification.


- **Sculta-Pipe language.** Chained primitives and operations with semantic selectors (`vertical`, `top_rim`, `top`, `sides`…) instead of vertex indices. `sculta spec` prints a ~485-token language reference. A GBNF grammar allows constrained decoding.
- **Kernel.** Double-precision watertight mesh kernel. It offers BVH-localized booleans, bevels, shell, Catmull-Clark subsurf, `loft`, helical `thread`, `sweep`, `text3d` and linear/radial patterns.
- **Strict booleans.** When a boolean only works by shifting the tool, strict mode (the CLI default) rolls back with `SCULTA_BOOLEAN_APPROXIMATE`, exits with code 3 and writes no output. `--no-strict` lets you inspect the result instead.
- **Checks and queries.** Relational placement (`on`, `align`), `clearance(a, b)`, 2D `section` queries, `features(part)` facts (planes, bores, wall thickness), and `sculta lint` craftsmanship checks with an assembly contact graph. Lint emits no extra tokens on clean builds.
- **Zero-GPU rendering.** A built-in 4-view or single-view PNG renderer (~2.8 ms) and dimensioned SVG blueprints (`sculta draw`).
- **Formats.** Imports `.glb`, `.obj` and `.stl`. Exports `.glb`, analytic B-Rep `.step` AP214 (verified against OpenCASCADE 8.0), `.3mf`, `.stl`, `.obj`, `.svg` and `.png`. `.blend` export is possible through an optional local Blender bridge.
- **Agent integration.** An MCP server with 4 tools (`eval`, `inspect`, `tx`, `export`) whose schemas total 900 `o200k` tokens. The 极客AI开源圈 article gives the schema as 789 token instead. The README's 900 is the primary figure; the article may have counted with a different tokenizer. A `SKILL.md`, `llms.txt`, `AGENTS.md` and an agent setup runbook are included. It is also on npm as `sculta-3d`.
- **Runs almost anywhere.** Edge runtimes (Cloudflare Workers and others), browsers, serverless, agent VMs, and no-network sandboxes such as ChatGPT's VM through an offline zip kit. An optional `sculta-server` HTTP worker ships with a `< 5 MB` Dockerfile.
- **Companion engines.** A goal planner chains Sculta with sibling wrong-nebula engines: Hullyeah (mesh conditioning, collision hulls), BoneDry (rigging, animation), Jolteon (lighting, rendering) and RootCause (world generation).

## Claimed benchmarks against Blender 5.3 `bpy`

All of these come from the README and were not independently checked:

| Metric | Blender `bpy` | Sculta |
|---|---:|---:|
| Cold-start eval + GLB export | 1,306.8 ms | 15.3 ms |
| Completion tokens (12-model total) | 294,661 | 84,551 (3.49× fewer) |
| Pass@3 (12 models, 9 labs, 67 paired trials) | 79.1% | 95.5% |
| Mean volumetric IoU (same run) | 0.768 | 0.944 |
| Peak memory | 223 MB | ~6–14 MB |

- **Tasks.** Six exact-dimension parts (flange plate, pipe tee, beveled enclosure, hex nut, subdiv mug, pedestal bowl). Results were scored with `trimesh` + `scipy` (Chamfer, Hausdorff-99, volumetric IoU, watertightness).
- **Pass@1 versus Pass@3.** The README's aggregate row gives Pass@1 of 55.2% for `bpy` against 67.2% for Sculta, and Pass@3 of 79.1% against 95.5%. The 极客AI开源圈 article stresses that the headline 95.5% is Pass@3, that Pass@1 is only 67.2%, and that 3 models got worse. It also notes that token savings reach up to 15.5× for some models (README: "up to **15.5×**").
- **Not every model passed more often first time.** Several models had a lower Pass@1 with Sculta than with `bpy` (for example `z-ai/glm-5.4`, 5/6 → 3/6). Sculta's gain is clearest at Pass@3 and in token use. The README adds that after later bevel fixes `claude-haiku-5.5` reached 6/6 Pass@1.
- **Robustness.** A 100-scene stress matrix reports 100 / 100 passes, with native, WASM and `trimesh` agreeing. A fuzz run of 11,000 ops reports 0 panics and byte-identical `.glb` output.

## Line count and limits (极客AI开源圈 article)

- **Shorter scripts.** For a flange with 5 mounting holes, the article says Sculta needs 4 lines while `bpy` needs 22 lines and reports 22 non-manifold edges. This example is not in the collected README.
- **Fewer calls.** The fused eval+export means one MCP call replaces six.
- **New language to learn.** Sculta-Pipe is a new DSL, not Python, so developers need time to learn it.
- **Mechanical parts only.** The article says it suits mechanical parts, not character sculpting or organic surfaces, and has no full rendering pipeline. It is built for agents, not human modellers.
- **Unverified benchmarks.** The figures are the author's own, cross-checked with `trimesh` but not reproduced by a third party.
- **Install routes:** `npx -y sculta-3d eval --strict --out part.glb script.sculta`; or build from source with `cargo build --release`; the MCP server runs with `npx -y -p sculta-3d sculta-mcp`.
- **Verdict:** worth installing if you build AI-generated 3D or industrial-part pipelines. The author would recommend it to a team only once the boolean kernel is stable and a third party has reproduced the benchmarks.

## Uses suggested by the Forma article

- **Agents building parts.** Agents generate mechanical parts, standard components, fixtures and assembly prototypes from text.
- **3D printing.** Batches of watertight, print-ready parts from parameters.
- **CAD and simulation.** STEP solids as input to FEA and structural calculations.
- **AIGC asset pipelines.** Basic geometry for games and digital twins.
- **Cloud batch modelling.** It runs on cloud functions or K8s with no GPU.

## Star growth

A weekly top-10 of rising AI repos (IT开发者生活, 2026-12-16) put Sculta third, with +11,142 stars that week, still described as 1.7MB with CLI and MCP. See [GitHub's fastest-rising AI repos](../ai-industry/github-fastest-rising-ai-repos-mid-december.md).

## See Also

- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Blender Skills](blender-skills.md)
- [img2threejs](img2threejs.md)
- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [Code Any Shape](code-any-shape.md), a 4B model that writes a constrained Blender DSL from an image
- [OpenTV](../ai-video-creation/opentv.md), which uses Sculta for 3D blockouts of film shots
- [sand3d (Sandflow)](sand3d.md): Apache-2.0 Python library over `bpy` with named parts and joints, aimed at the same LLM-modelling problem
- [ArtCraft](../ai-video-creation/artcraft.md): 17 agent-drivable native Rust apps (CLI, JSON channel, MCP)
- [Bob](bob.md): MIT engine in Rattle that runs Sculta-Pipe scripts; benchmarks itself 1.7x faster than Sculta

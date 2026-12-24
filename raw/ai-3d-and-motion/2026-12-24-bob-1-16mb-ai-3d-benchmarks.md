# 仅1.16MB！开源Bob让AI出3D (Only 1.16 MB: open-source Bob lets AI make 3D)

> Source: https://mp.weixin.qq.com/s/Rg_CUAXHc2wt0OYGcIcmmQ
> Collected: 2026-12-24
> Published: 2026-12-24 (WeChat account 寅时三刻; image post with caption)

> **Note:** The caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. GitHub metadata checked at collection: 3764 stars, MIT, last push 2026-12-24.

## Facts the wiki cites

- Bndrwe/bob, open-sourced less than a week earlier, MIT, 3,544 stars at the time of the post, and launched on Product Hunt.
- Pitch: instead of installing a large Blender, writing complex scripts and waiting for renders while the AI can't see its own intersections and holes, Bob packs modeling, physical lighting, CPU path tracing, skeletal animation and 3D-print export into one 1.16 MB zero-dependency single file written for agents.
- Benchmark per the post (official 31-part build-and-export-GLB test): Bob averages 3.16 ms for the whole run with peak memory 1.83 MB; on average 218 times faster than Blender 4.0.2 (up to 409 times); script tokens drop from 719 to 69.7.
- Self-check: after each part Bob reports watertightness, holes, volume and part-gap warnings; e.g. a cup body and handle 5 mm apart, the AI reads the warning, adds a union line and reruns.
- Built in: CPU path tracing, metal / glass / subsurface materials, hair and grass, rain, snow and fog, basic walk and run skeletons; one photo() line for a window-lit studio; outputs PNG, looping GIF, GLB, and STL and 3MF for slicers.
- Agents: ships a Claude Code Skill and an MCP service; the agent reads bob spec once (about 1000 tokens) and then takes plain-language requests.
- Limits: aimed at parametric modeling, structural parts and quick prototypes; film-grade character sculpting still needs professional art software. Linux is the most mature build; native Windows/Mac and the bob-gpu GPU build are experimental and fall back to WSL/Docker when needed. Exported GLB has no hand-made UVs by default; a script in the repo adds them for texture painting in game engines.

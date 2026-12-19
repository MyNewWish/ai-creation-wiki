# 1.5K Star！把整个 AI 工作室塞进 Blender：这个开源插件彻底重做了 3D 工作流！

> Source: https://mp.weixin.qq.com/s/kuPC6-Vm6h2HT0c0AW790g (WeChat article by 开源星探)
> Collected: 2026-12-19
> Published: 2026-12-02

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Facts stated by the article

- A Blender extension with 1.5K Star generates images, video, 3D models, PBR materials and sound in the viewport, with a built-in MCP server for agents.
- The author saw a video of an AI agent (Claude Opus 5.5) working in Blender 5.2 on a Mac for 84 分钟 with no human intervention — modelling, materials, lighting, rendering and audio mixing — producing a deep-sea station short called 「Hadal」, operating native Blender through this open-source plugin (scenario-labs/blender-plugin).
- Scenario has made generative AI tools for the games industry since 2021. The plugin needs Blender 5.0 or later.
- PBR materials use Scenario's own PATINA models, outputting five maps — base color, normal, roughness, metalness, height — seamless and applied to the selected mesh. Variants: PATINA Material (text to PBR), PATINA Image to Maps (photo to PBR set), PATINA Material Extract (separate one material from a photo with several), Scenario Texture (single seamless base colour).
- Local MCP server at http://127.0.0.1:9876/mcp for Claude Code, Codex, Cursor, Claude Desktop: read scene state, select objects, screenshot, quick render, plan camera paths, call Scenario generation.
- Blockout: a scene description (example: an abandoned subway station with six platforms, two tracks and rusty benches) becomes colour-coded primitives in a Blockout collection; four density modes Simple, Medium, Advanced, Expert; can follow a reference image.
- Render Image captures the current view (lighting, materials, camera) and restyles it with a style reference; Render Video uses multi-frame timeline capture plus camera path planning plus style reference so camera motion matches the scene.
- Also: 3D mesh from text, reference or multi-view images, in-place edits of a selected mesh; audio (speech, music, SFX) into the Sequencer; 360/HDRI generation with upscaling applied to World; floating composer; Film tasks defining shot sequences in JSON recipes; prompt helper (spends a few credits); Studio view.
- Closing view: it does not replace artists but embeds AI generation into the existing workflow.

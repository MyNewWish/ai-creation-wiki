# 4万星开源神器！动嘴就能操控 Blender 建 3D 场景 (40k-star open-source tool: control Blender by talking)

> Source: https://mp.weixin.qq.com/s/br3zMOySZwtbGAnUTnF8_A
> Collected: 2026-12-26
> Published: 2026-12-26 (WeChat account 晚风逐云开)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- MCP for Blender (formerly blender-mcp, now mcp-for-blender, GPL-3.0) at 40,785 stars and 3,854 forks: natural-language requests from Claude, Cursor, VS Code or Antigravity drive Blender to model, assign materials, light, and screenshot the viewport to check and revise.
- Early LLM-written Blender scripts failed because the AI couldn't see the result (objects floating off, black materials, clipping); visual verification fixes this by letting the AI capture multi-angle, camera, wireframe, X-ray views or renders and correct itself.
- Free vs Premium: everyday modelling, scene building, scripting and Poly Haven assets are free; Meshy / Hunyuan3D / Rodin generation needs your own API keys or the paid Premium credits.
- Four pitfalls from the Issues (#339, #387): don't pip install uv (use the official installer, e.g. winget install --id=astral-sh.uv -e); fully quit the AI client from the Windows tray and keep Blender open so the addon socket runs; old uvx blender-mcp configs still work; press Ctrl+S before big changes because the AI can run Blender Python directly.

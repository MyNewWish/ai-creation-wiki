# 太牛了！20个开源工具打造自己的3D工作室

> Source: https://mp.weixin.qq.com/s/aeWCKUq5NqfYiL9mHUztxA (WeChat article by 比特喵资源站)
> Collected: 2026-12-19
> Published: 2026-12-19

> **Note:** The full post is copyrighted by its author and is not reproduced here. It is a one-line-per-item list; this file keeps the items and links the wiki cites, paraphrased in English.

## Items, grouped as the post groups them

- Opening line: stop making AI video slop; feed this toolset to GPT-6.3 Astra and it can build a hyper-realistic 3D studio. 20 个 open-source repos, all free.
- Building scenes: Astra 3D Studio (describe a scene, render in the browser; github.com/0xCodez/astra-3d-studio); three.js; Vite; Highwater (an open-source finished game made with this set; github.com/0xCodez/highwater).
- Directing AI: Codex CLI (run Astra in the terminal); Claude Code ("as director, handles films and trailers"); T3 Code (Codex and Claude in one window); Game Studio (Three.js scenes with playtesting; github.com/openai/plugins/tree/main/plugins/game-studio); Playwright skill (github.com/openai/skills/tree/main/skills/.curated/playwright).
- Modelling and assets: Blender; MPFB2 (realistic human characters; makehumancommunity/mpfb2); Blender MCP (ahujasid/blender-mcp); Poly Haven assets (Poly-Haven/polyhavenassets); glTF-Transform (donmccurdy); meshoptimizer (zeux).
- Engine and testing: Unreal Engine (EpicGames/UnrealEngine); Unreal MCP (chongdashu/unreal-mcp); Playwright (microsoft/playwright); SwiftShader (google/swiftshader, test rendering without a GPU); FFmpeg.
- Pipeline: requirements → modelling → textures → engine → testing → delivery.

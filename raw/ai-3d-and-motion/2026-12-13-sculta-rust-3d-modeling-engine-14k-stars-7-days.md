# 7天狂揽1.4 万星，登顶Rust榜：3D 建模引擎，在Github上杀疯了。

> Source: https://mp.weixin.qq.com/s/SP5O9STRmYs5RGOq_2kyFQ (WeChat article by 极客AI开源圈)
> Collected: 2026-12-14
> Published: 2026-12-13

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 1 short quote. Read the original at the source link above.

## Claims

- Sculta: headless 3D modeling engine for AI agents, replacing bpy scripting of Blender (953 MB). "1.2MB 原生二进制", 0.8 MB WASM; no GPU or Python.
- Pipe syntax `box | bevel | shell | cut`. Flange with 5 holes: 4 lines vs 22 in bpy (which reports 22 non-manifold edges). A new DSL to learn.
- Strict watertight CSG; `sculta lint` checks; STEP export verified with OpenCASCADE. Mechanical parts only, not organic shapes.
- MCP: 4 tools, 789-token schema; fused eval+export, one call replaces six.
- 12 models, 9 labs: completion tokens 294661 -> 84551 (3.49x, up to 15x); pass 79.1% -> 95.5%; IoU 0.768 -> 0.944.

## Caveats

- GPL-3.0 copyleft applies to distributed changes or closed SaaS. The author is moving to MIT/Apache-2.0; LICENSE not yet changed.
- 95.5% is Pass@3; Pass@1 is 67.2%; 3 models got worse. Author's own benchmarks, trimesh-checked, no third-party reproduction.
- No real render pipeline; for agents, not human modellers.

## Install

```
npx -y sculta-3d eval --strict --out part.glb script.sculta
git clone https://github.com/wrong-nebula/sculta && cd sculta && cargo build --release
npx -y -p sculta-3d sculta-mcp
```

Renamed from Forma; early tutorials don't match. Use npm package `sculta-3d`.

## Verdict

Worth it for AI 3D or industrial-part pipelines; skip if you model by hand. Team recommendation waits for a stable boolean kernel and reproduced benchmarks.

Repo: github.com/wrong-nebula/sculta

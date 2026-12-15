# 专为AI agent开源的3D建模引擎Forma，仅1.7MB在GitHub斩获11.7Kstar！

> Source: https://mp.weixin.qq.com/s/pqEJWUSQr7i3JbkEGkPMPw (WeChat article by AIGitHub)
> Collected: 2026-12-14
> Published: 2026-12-07

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 2 short quotes. Read the original at the source link above.

## What it is

- Forma: open-source headless 3D modeling engine made for AI agents rather than human designers; 1.7 MB; 11.7K GitHub stars at the time.
- Pitch: replaces driving Blender via Python, which is slow to start, memory-heavy and unstable for repeated agent calls.
- Described as "无头 B-rep 3D 建模引擎", built on "B-rep 边界表示 + CSG 布尔运算".

## Features (paraphrased)

- CSG booleans (union/subtract/intersect) producing watertight solids.
- Forma-Pipe: declarative pipe language that LLMs emit directly.
- Built-in MCP server for Claude Code, Cursor etc.
- GLB, STL, STEP import/export; geometry checks; transactional edits with rollback.
- No GPU needed; CPU only; fits containers and cloud functions.

## Claimed benchmark vs Blender 5.3 bpy

12 models (Claude, Gemini, GPT, Qwen, GLM, DeepSeek…), 67 paired trials:
- Pass@3: 79.1% -> 95.5%.
- Completion tokens: 294.7k -> 84.6k; every model used fewer, up to 15.5x.
- Mean volumetric IoU: 0.768 -> 0.944.

## Suggested uses

Agent-built mechanical parts, fixtures and prototypes; batch print-ready parts; STEP solids for FEA; basic geometry for games and digital twins; cloud/K8s batch modelling without GPUs.

## Link

GitHub: https://github.com/wrong-nebula/forma

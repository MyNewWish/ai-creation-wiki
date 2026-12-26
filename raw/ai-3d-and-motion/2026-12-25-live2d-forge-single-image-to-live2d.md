# 单图变Live2D！纯WebGPU开源 (Single image to Live2D, pure WebGPU, open source)

> Source: https://mp.weixin.qq.com/s/Bh9SJEip80PMHJn2wAD9bg
> Collected: 2026-12-26
> Published: 2026-12-25 (WeChat account 程序杂记4216; image post with caption)

> **Note:** The caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- Turning a static anime illustration into Live2D used to mean hand-splitting dozens of PSD layers and outsourcing rigging, often one to two weeks.
- Live2D Forge (pengx17/live2d-forge), MIT, 700+ stars in three weeks: a single PNG/JPG is split into 49 layers, 21 bones solved in seconds, compiled to a single-file K2D2, played in the browser with pure WebGPU at 60fps, with no commercial Cubism SDK dependency.
- The early version had nearly 9万 lines of hard-coded logic that broke on new images; the author deleted 6.5万 lines, keeping a 69-line SKILL.md, a frozen layer_ir.json blueprint and 6 Pion commands (prep/gen/cut/pack/verify/site). A new character means a new blueprint, not new code.
- AI only fills in what's hidden: face passes are fed only the original; cut restore locks visible regions 100% back to the original art along a distance field. Removing the original from the reference list for backing-layer repair dropped bangs bleed correlation from 0.9450 to 0.0288. Each eye has 8 layers; the mouth is a 21-cell viseme grid.
- pack solves the harmonic equation Δw=0 for weights; 21 bones with spring-damping; 18 four-node hair chains with S-shaped travelling waves. Offline it bakes form normals and strand hair-flow fields from 2D silhouettes, so it reacts to window light, lanterns and 7 art styles without dirtying skin colour; supports face capture, gyroscope and Gemini voice lip-sync.
- verify runs 7 hard checks, plus zero-history blind review and a CI token ratchet.
- Five limits: anime only (semi-realistic removed); pure WebGPU with no WebGL fallback; deep side views and big arm waves are still limited; output is open K2D2, not .moc3; the full local flow needs Pion and a Gemini API key.

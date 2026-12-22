# 1.15MB单文件！3天爆火的开源3D引擎 (A 1.15 MB single-file open-source 3D engine that went viral in 3 days)

> Source: https://mp.weixin.qq.com/s/5JQohZ-AGzYBYk-TnzxgUA
> Collected: 2026-12-22
> Published: 2026-12-21 (WeChat account GH开源捕手)

> **Note:** The post is the author's copyright and is not reproduced. It is an image post (14 images, not transcribed); this excerpt paraphrases its caption in English, keeping names and numbers.

## Facts the wiki cites

- Framing: having AI write scripts to drive traditional heavyweight 3D software means slow cold starts and heavy token use.
- Bndrwe/bob passed 2,400+ stars in 3 days.
- The whole program is a single dependency-free static file of 1.15 MB, packing 3D modelling, lighting, materials and path-traced rendering; MIT licence, friendly to commercial use.
- Author's own test against Blender 4.0.2, full flow of start, model and export GLB, rendering not timed: executable plus data about 130:1 (1.15 MB vs 149.04 MB); full flow 217.4 times faster; peak memory 109.8 times lower.
- The core is written in Rattle, Anthropic's newly open-sourced verification language, with built-in MCP batching and self-checks for gaps and closure between parts, so AI can fix its own scripts.
- Stated limits: native on Linux x86-64 only (Windows and Mac through WSL or Docker); the release build renders on the CPU path tracer by default; suited to parametric parts, not a replacement for hand sculpting and skeletal animation.
- Closing question to readers: use it to have AI make 3D-print parts, or product renders?

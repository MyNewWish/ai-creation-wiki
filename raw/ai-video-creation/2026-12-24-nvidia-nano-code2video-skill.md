# 英伟达开源了一套专门教AI制作3D视频的Skill，支持Blender Three.js GLSL C++四种技术路线 (NVIDIA open-sourced a skill that teaches AI to make 3D videos, with Blender, Three.js, GLSL and C++ routes)

> Source: https://mp.weixin.qq.com/s/d5b1yQEDjpKXstxt3qX7uQ
> Collected: 2026-12-25
> Published: 2026-12-24 (WeChat account 宥歆的AI研究笔记)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- NVIDIA open-sourced nano-code2video, a skill that adds 3D animation abilities to Codex, Claude Code and similar coding tools; repo NVlabs/nanolize, Apache-2.0.
- Across 23 video projects compared with and without the skill: 51.4% less code, 68.7% fewer session tokens, 53.2% lower cost. The hook claims nearly 70% fewer tokens with GPT-6.3 Astra.
- Four routes: Blender (realistic scenes, cinematic lighting), Three.js (browser 3D, product showcases, interactive video), GLSL (lighting, particles, procedural effects), C++ (custom rendering, high-performance graphics).
- Difference from video-generation models such as Seedance or Kling: you get the source code as well as the video, so you can change camera parameters, swap day for night, change a product's colour, background or logo and re-render, and keep versions in Git. Useful for commercial ads, product films and 3D animation orders.
- NVIDIA plans to open-source an autonomous film production system where many agents handle modelling, materials, camera, lighting and rendering.
- Case repo nanolize/code2video-nano: rendering source and creative prompts for 21 video projects and 23 comparisons, 46 versions in total, including a cyberpunk city, a black hole, a space elevator, a Dyson sphere, a lighthouse in a storm and a mech battle.
- Supported clients: Claude Code, Codex, Cursor, Gemini CLI / Antigravity.
- Suggested install prompt asks the agent to install nano-code2video and nano-coding, study the case repo, reproduce the Cyber Harbor Bridge case first, set up render-and-screenshot feedback, compare with and without the skill, and not to sacrifice quality for fewer tokens or call paid services without confirmation.

# cpp-3d-styles

> Sources: AI程序员张总 (WeChat), "630 种 3D 动画风格开源了，程序员也能用 C++ 拍电影！", 2026-12-13
> Raw: [2026-12-13-cpp-3d-styles-630-3d-animation-styles](../../raw/ai-video-creation/2026-12-13-cpp-3d-styles-630-3d-animation-styles.md)
> Updated: 2026-12-31

## Overview

cpp-3d-styles is an open-source GitHub project that packages **630 3D animation styles** as a ready-to-use C++ code library. With an AI coding agent, you make 3D animation by writing and editing code, then rendering it to video. It ships a **Code to Video** skill for agents. The source is a short WeChat picture post; it gives no owner, licence, link or star count ("GitHub 项目名称：cpp-3d-styles"), and only its caption text was collected.

## What it offers

- **630 styles, each with a demo.** Every style has a 6-second demo video, a description and its C++ source. You browse the demos, pick a look, and build on that style's code.
- **Precise edits.** Scene, characters, lighting, materials, camera and animation are defined separately in code. You can change one thing without regenerating the rest: a car's speed, the camera angle, the sun's position, or the exact second the car starts to turn.
- **Code to Video skill.** An agent picks a style for a story, edits the code, checks the render, and outputs an MP4 plus editable source.

## The argument

The post frames video as a software project. This is a response to common generative-video problems:
- a character's look changes between shots
- one wrong motion forces a full regeneration
- a lighting result can't be reproduced

In code, software habits carry over: characters, motions, camera moves and lighting/material styles become reusable components, and Git tracks every revision. Over time they build up a personal library of digital film assets. Suggested uses: programming-teaching animations, product promos, 3D data visualisation, popular-science videos and industrial-principle demos.

## See Also

- [huashu-art-motion](huashu-art-motion.md): another agent skill that animates art styles in code
- [Free repos for a code-built film studio](free-repos-film-studio-list.md): code-first video toolkit list (Remotion, HyperFrames, Three.js…)
- [teardown (elvarofficial)](../ai-3d-and-motion/teardown.md): code-built 3D simulations recorded to MP4
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [NVIDIA nano-code2video](nano-code2video.md): lean-code skill for agent-made 3D films (Blender, Three.js, GLSL, C++); 68.7% fewer tokens in NVIDIA's 23 comparisons
- [Five free tools that save video-model credits](five-free-tools-without-video-models.md): claymation (clay stop-motion in code), china (open viral-film workflow), EasyGame (18-platform mini-game publishing), cpp-motion-guide, LocAvatar
- [Ashen](../ai-3d-and-motion/ashen-engine.md): free code-only 3D film engine for Windows (Python + ModernGL, procedural scenes and shaders, runs on integrated graphics); no realistic people yet

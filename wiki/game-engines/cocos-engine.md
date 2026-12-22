# Cocos Engine (Cocos Creator runtime)

> Sources: Cocos, cocos/cocos-engine GitHub README and repository metadata, collected 2026-12-10; nexu-io, OpenGame README, collected 2026-12-10
> Raw: [cocos-engine-readme](../../raw/game-engines/cocos-engine-readme.md); [opengame-readme](../../raw/ai-game-creation/opengame-readme.md)
> Updated: 2026-12-22

## Overview

Cocos Engine (`cocos/cocos-engine` on GitHub) is the open-source runtime framework behind the Cocos Creator editor, a free, cross-platform 2D/3D game development tool. The engine is roughly half C++ (low-level infrastructure, renderer, scene management, native platform adaptation) and half TypeScript (the user-facing API). It is meant to ship inside Cocos Creator, not to be used as a standalone library. It targets native, web and "instant game" platforms such as WeChat Mini Game and TikTok Mini Games.

## Relationship to Cocos Creator

- **Cocos Creator** is the editor and the overall product. The README calls it "the new generation of game development tool in Cocos family".
- **Cocos Engine** is the runtime library that the editor embeds. The README says it is "designed to only be the essential runtime library and not to be used independently".
- To modify the engine, fork the repo and point the editor at it using the Creator "custom engine" (Engine Customization) workflow.
- It carries over traits from earlier Cocos versions: a C++ core, an intuitive editor and cross-platform support.

## Platforms

Windows, Mac, iOS, Android, HarmonyOS, Web, Facebook Instant Games, WeChat Mini Game and TikTok Mini Games.

## Architecture and features

| Area | What the README says |
|------|----------------------|
| Graphics (GFX layer) | Abstraction over modern graphics APIs: Vulkan on Windows and Android, Metal on macOS and iOS, WebGL on web. The repo's topics also list WebGL2 and WebGPU. |
| Language split | C++ for low-level infrastructure, renderer, scene management and native platform adaptation; heavy work keeps moving to native code. The user-level API is TypeScript (VSCode recommended). |
| Render pipeline | Fully customizable; built-in forward and deferred pipelines on every platform. |
| Materials and shaders | Cocos "effect" format based on GLSL 300, automatically converted to each runtime's format. Surface shaders let you customize the material while keeping a universal lighting model. |
| PBR | The standard effect is physically based, with a physically based camera and lighting in physical units. |
| Other systems | Animation, physics, particles, terrain editing, a complex UI system, instant preview. |

## Developing the engine

- Prerequisites: node.js v9.11.2+ and gulp-cli v2.3.0+.
- Setup: clone the repo, then run `npm install`, which downloads and builds the engine's dependencies.
- Build: inside Cocos Creator the engine rebuilds automatically when the editor opens. Outside the editor, run `npm run build`. Native development has its own `native/README.md`.
- Pull request requirements:
  - follow the C++ and TypeScript style guides and use ESLint and the C++ lint auto-fix tools
  - link related issues
  - pass CI
  - get a review from file owners or engine developers
  - get one valid approval from the engine architects

## Repository facts (as of collection)

- Primary language C++; default branch v3.8.9; latest GitHub release 3.8.8 (published 2025-12-16).
- 9984 stars; repository created 2015-12-05; last push 2026-11-25.
- License: the README badge says MIT, but GitHub reports the license as NOASSERTION. The license files live under `licenses/`.

## Related resources

- Tutorial project: *Mind Your Step 3D* (`cocos/cocos-tutorial-mind-your-step`).
- `cocos/cocos-test-projects` has unit-test scenes for every engine module, and `cocos/cocos-example-projects` has demo scenes.
- `cocos/awesome-cocos` lists community tools and showcases.
- Docs: docs.cocos.com/creator/manual/en/; API reference: docs.cocos.com/creator/api/en/; usage docs repo `cocos/cocos-docs`.

## Used by

- [OpenGame](../ai-game-creation/opengame.md), an AI game agent, credits Cocos Creator / Cocos Engine (MIT) as the "Open-source game engine runtime powering offline-playable mini-game templates".

## See Also

- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md)
- [Open source games list](../open-source-games/open-source-games-list.md)
- [Three.js skill VFX in xianmen](threejs-skill-vfx-xianmen.md)
- [Game vs graphics vs rendering engines](game-graphics-rendering-engines-landscape.md): where Cocos sits among open-source engines
- [Cocos Creator + MCP, stage first](../ai-game-creation/cocos-creator-mcp-stage-first.md): letting an agent build editable scenes in Cocos Creator

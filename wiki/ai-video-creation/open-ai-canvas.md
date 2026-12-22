# Open AI Canvas (影策 / Yingce)

> Sources: ddcat-ai, open-ai-canvas GitHub README and repository metadata, collected 2026-12-10
> Raw: [open-ai-canvas-readme](../../raw/ai-video-creation/open-ai-canvas-readme.md)
> Updated: 2026-12-22

## Overview

影策 (Yingce; repo ddcat-ai/open-ai-canvas, TypeScript frontend + Go backend, MIT) is an open-source AI film and short-drama workbench. Its README is in Chinese. As of collection: 2251 stars; created 2026-07-22. The README warns that it is still under rapid development, and by default suits personal, local or trusted deployments: it should not be exposed as a public multi-user service without security configuration.

## Features

- **Novel-to-film pipeline.** It adapts the novel, splits it into episodes, extracts characters, props and scenes, and makes structured storyboards. Video is generated segment by segment: from segment 2 on, the previous segment's last frame becomes the first frame. Every step can be taken over by hand.
- **Infinite canvas.** Nodes, minimap, undo, import of third-party canvases and read-only sharing.
- **Canvas Agent.** Works directly on the canvas using assets, skills and context. Generation still goes through approval and credit checks.
- **Other workbenches:**
  - timeline editing with subtitle transcription and server-side export
  - plugin-based model protocols
  - bundled community skills (short-drama director, camera moves, H3 video prompts)
  - async task queue
  - storage on local disk, Aliyun OSS or Tencent COS
- **Admin backend.** Users, announcements, prompt templates, credits, redeem codes and payments, so it can be run as a paid service.
- **World engine (in beta for the next version).** A 3D world for staging scenes, cameras and animation. You can tell the agent to move a character between marked points, and it generates keyframes.

## Running it

Needs Bun and Go 1.25 (and Docker Compose for container development). The frontend serves at `http://localhost:3000`, and the backend at `127.0.0.1:8080`.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [AID Studio](aid-studio.md)
- [Toonflow](toonflow-app.md)
- [连镜 (video-canvas)](video-canvas.md), a similar MIT canvas workbench with multi-user credits
- [dsh-image-gen](dsh-image-gen.md): agent-readable tldraw canvas for sketch-to-image and circle-to-edit inside DeepSeek Harness

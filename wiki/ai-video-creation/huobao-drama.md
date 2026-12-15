# Huobao Drama (火宝短剧)

> Sources: chatfire-AI, huobao-drama GitHub README and repository metadata, collected 2026-12-10
> Raw: [huobao-drama-readme](../../raw/ai-video-creation/huobao-drama-readme.md)
> Updated: 2026-12-10

## Overview

Huobao Drama (chatfire-AI/huobao-drama, TypeScript) is a full-stack platform for automated AI short-drama production. It aims to generate a full short drama from one sentence. It automates the whole chain: script generation, character design, storyboard breakdown and video compositing. As of collection: 18346 stars; created 2026-01-05.

## Architecture

- **Frontend:** Nuxt 3 + Vue 3, in pure CSS.
- **Backend:** Hono + Drizzle ORM + **Mastra AI Agents** + better-sqlite3.
- **Agent skills:** stored as `SKILL.md` files under `backend/workspace/skills/` and editable in the UI.
- **Desktop:** an Electron app for macOS and Windows. Data lives in the user-data directory.
- **Four built-in agents:**
  - `script_rewriter`: novel → formatted script
  - `extractor`: characters, scenes and props
  - `storyboard_breaker`
  - `prompt_generator`: image and video prompts

## Licence

**CC BY-NC-SA 4.0**, a non-commercial licence (GitHub detects it as NOASSERTION). Commercial use, including paid services and commercial deployment, needs the author's written permission.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [DramaClaw](dramaclaw.md)
- [Toonflow](toonflow-app.md)

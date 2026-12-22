# LangCore Live2D Studio README: excerpt

> Source: https://github.com/Misakago/langcore-live2d-studio (README.en.md at commit e259b2833eefd822c8b7baba7c9e8c0ab4f0dcb8, 2026-12-22; stars, licence and dates from GitHub search)
> Collected: 2026-12-22
> Published: unknown

> **Note:** The code is AGPL-3.0-only and the artwork CC BY-NC-ND 4.0, so the README is not snapshotted whole; this excerpt paraphrases the facts the wiki cites, keeping names and numbers. Community links and QR codes omitted. Repository metadata at collection: 3892 stars, AGPL-3.0, TypeScript, created 2026-12-09, last push 2026-12-22.

## Facts the wiki cites

- Security warning at the top of the README: a third-party LangCore-Live2D-Studio-x64.7z archive and the LangCore-Live2D-Studio-x64.exe inside it were not published by the project and are suspected to contain malware; get it only from the official repository, official Releases or the listed sites; if you ran it, disconnect and do a full scan.
- Banner: Dec 10–11, 2026, #1 in JavaScript two days in a row, #6 overall on Dec 10.
- Tagline: one character sheet, 47 layers; turn on your camera and the character follows your head turns, blinks and smiles. Online demo on Cloudflare Workers plus a mainland China mirror. Press W to see the mesh.
- The rig starts with one sheet split into 47 layers using Nano Banana 3; WebGL2 deforms the layers; MediaPipe tracks 52 facial signals locally.
- Four-pass layer split: start with a front-facing full-body image; body → face and hair in parallel → eyes; up to 21 character parts plus one background; check hair roots, shoulders, neck and lashes in compare.jpg; add mouth shapes, closed eyes and clothing layers as needed.
- 47-part rig details: 7-layer eyes per eye (sclera, iris, dual highlights, starry overlay, upper/lower lashes, crease, happy closed lid); 6-layer AIUEO + VBridger mouth; layered hair, jacket, pleated skirt, straps, ribbons, glow.
- Zero-SDK WebGL2 2.5D engine (banana-live2d-player): no closed-source Cubism SDK; 4×4 cubic Bézier surface FFD, 1D Bézier path deformation, Body → Neck → Head forward kinematics.
- Physics3: 12 coupled spring-pendulum chains for bangs, side/back hair, ahoge, cat ears, eye highlights, lashes, skirt, ribbons.
- Local face tracking: bundled MediaPipe Face Landmarker (ARKit 52), One-Euro filter, microphone lip-sync, Privacy Mode enabled by default (shows landmarks instead of the camera image).
- Layer lightbox: inspect any of the 47 layers at 50%–500% zoom and download single-layer PNG.
- Transparent Desktop Pet Mode (local dev): frameless, always-on-top Windows overlay with click-through, dragging and resizing; cursor tracking.
- Desktop and mobile UI in 简体中文 / 繁體中文 / English / 日本語 / 한국어.
- Agent Skill nb3-live2d-studio (.agents/skills/nb3-live2d-studio/SKILL.md): 6-phase orchestrator with references for batch split, 47-part decomposition and Nano Banana 3 prompts, WebGL2 rig and physics, Studio UI and tracking, packaging, Playwright visual QA and Cloudflare deployment; for Antigravity, Claude Code, Cursor etc.; copy it into your workspace and give the agent a character reference sheet.
- Run: pnpm install, pnpm run dev; pnpm run build makes a self-contained static bundle with zero external CDN; pnpm run deploy to Cloudflare Workers Static Assets.
- Decentralized packages via ?pkg=owner/repo: full 47-layer characters, accessories, declarative expression/motion/theme packs, and sandboxed iframe widgets loaded from any public GitHub repo, client-side, no PR or redeploy; official template Misakago/langcore-live2d-package-template; sandboxed script plugins never auto-run from URLs and need explicit approval; third-party content is the authors' responsibility.
- SAR cards: pick art and effects, export MP4 or .sarcard.json.
- Community Workshop lists 45 works by creators (e.g. 42-, 48- and 87-layer community rigs).
- Licences: source code (src/, scripts/, .agents/, configs) AGPL-3.0-only, so distributing builds requires corresponding source and network-served modified versions must offer source; character art, split-layer models and demo assets CC BY-NC-ND 4.0 by default; gallery characters carry their own LICENSE.md.

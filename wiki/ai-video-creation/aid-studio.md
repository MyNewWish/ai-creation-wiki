# AID Studio

> Sources: shijue-aid, AID Studio GitHub README and repository metadata, collected 2026-12-10
> Raw: [aid-studio-readme](../../raw/ai-video-creation/aid-studio-readme.md)
> Updated: 2026-12-10

## Overview

AID Studio (shijue-aid/aid-studio, Java, MIT) is a self-hostable, open-source film-creation workbench for 漫剧 (AI comic dramas), short dramas and short films. Its README is in Chinese. The repo is mirrored on AtomGit. As of collection: 2017 stars; created 2026-07-19.

## Workbenches

- **Pipeline creation:** write or import a script, prepare characters and scenes, generate video shot by shot from the storyboard, then add voice-over, sync audio and preview the cut.
- **Infinite canvas:** nodes and links for text, image, video and audio, with multi-user collaboration.
- **Director's desk (导演台):** camera positions, composition and camera paths, with a camera monitor.
- **3D previs stage (3D 预演台):** grey-box sets, lighting and blocking on a timeline, recordable as previs clips.
- **Admin backend:** models, billing, agents, skills, compute nodes and tasks.

Deployment uses Docker or systemd. The recommended setup path is the "AID agent" running in **OpenCode**, which walks you through server checks, install, storage and model configuration, and troubleshooting in one conversation.

## Notes

The project code is MIT, but model calls, storage and compute may cost money. Sponsors offer hosted MiniMax H3 APIs (see [MiniMax H3](minimax-h3.md)). There is also an official AID model relay (中转站) pre-wired in the backend.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Open AI Canvas (影策)](open-ai-canvas.md)
- [ArcReel](arcreel.md)

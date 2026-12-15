# CS Board (白板声画工坊)

> Sources: ChenShuo2004, cs-board GitHub README and repository metadata, collected 2026-12-10
> Raw: [cs-board-readme](../../raw/ai-video-creation/cs-board-readme.md)
> Updated: 2026-12-10

## Overview

CS Board (ChenShuo2004/cs-board, MIT, Python) is an open-source, local-first workbench for **whiteboard-animation and animated-infographic videos**. You upload reference audio, paste Chinese copy, and pick one of 12 built-in visual templates or supply character and style references. As of collection: 819 stars; created 2026-08-21. It was listed in AtomGit's G-Star featured projects.

## How it works

- **The chain:** local voice cloning → content breakdown → AI illustration → object-level hand-drawn stroke animation → Chinese subtitles → MP4.
- **Voice.** Voice cloning uses your own IndexTTS 2.5 service (Gradio or FastAPI), so reference audio stays on your machine.
- **Three modes:**
  - standard (template direct)
  - custom reference (a style image plus up to five characters, for a fixed IP)
  - animated infographic, aligned to the narration timing
- **Checkpoints** at every stage, so you can redraw one image without rerunning upstream steps.
- **Shared queue.** A LAN team can share the production queue. Data lives locally in `.webapp/`.
- **Platforms:** Windows 10/11, or macOS 15+ (required for Remotion rendering).

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Story to Hand-drawn Video](story-to-handdrawn-video.md)

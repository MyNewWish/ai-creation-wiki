# Archify: an agent skill that turns ideas or codebases into interactive, editable HTML diagrams

> Sources: tt-a1i/archify GitHub README and repository metadata, collected 2026-12-27; 初识 AI 实验室 (WeChat), "11.4万星！画图熬夜彻底终结了？", 2026-12-26
> Raw: [archify-readme-excerpt](../../raw/content-tools/archify-readme-excerpt.md); [2026-12-26-archify-114k-stars-diagram-skill](../../raw/content-tools/2026-12-26-archify-114k-stars-diagram-skill.md)
> Updated: 2026-12-27

## Overview

**Archify** (tt-a1i/archify, Apache-2.0, 114603 stars at collection) is a diagramming skill for Claude Code, Codex, Cursor, Devin, OpenCode and GitHub Copilot. You describe an idea or point it at a repository. It returns a **validated, self-contained interactive HTML diagram**, which anyone can open without installing Archify. A WeChat post notes its rise from about 5700 stars in July to 113,961 by late December.

- **10 diagram types.** Architecture, Workflow, Sequence, Data Flow, Lifecycle, ERD, Class, Tree, Timeline and Waterfall.
- **Offline `Shift+E` Direct Edit.** You can drag and restyle in 7 types. Sequence, Timeline and Waterfall keep positions locked, which the WeChat post describes as label-only editing for 3 types.
- **8 visual presets,** 4 of them hand-drawn.
- **Export.** `.excalidraw`, and `.pptx` from the CLI only.
- **One-page answers ("Explainer").** The conclusion comes first, then one panel per question. Claims cite numbered sources, and repository excerpts are pinned to a commit. Pages export as a long PNG/WebP/JPG image or print to PDF.
- **Architecture Diagnosis** in 8 languages. It finds dependency cycles, coupling, hotspots and layer-rule breaks, each linked to source, and writes a fix task for the agent.
- **Story video.** Export records 1080p MP4 or WebM at 60 fps.
- **PR walkthrough.** Marks a PR's changes on the diagram. A CI action guards against diagram drift.

**Install:** tell the agent to read `https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt`, or run `npx skills use tt-a1i/archify@archify --agent codex`. There is also a DeepSeek Harness plugin.

## For creators

- **Explain systems visually.** Diagram a game's systems (economy loop, state machines, save data as an ERD) or a video pipeline, then ship the HTML as an interactive page or record it as a Story video for an explainer.
- **Non-engineering uses work too.** A community example turns a four-day city-walk guide into a clickable itinerary.

## Caveats

- **Check complex repository diagrams by hand.** Both the README and the WeChat post say this, and the post's author didn't test it locally.
- **Update check.** It pings a fixed manifest about once a day to show an optional update reminder. It never installs anything, and an environment variable turns it off.
- **Sponsors are separate.** The README carries sponsor and API-relay promotions that are unrelated to the project. Archify itself is free and open source.

## See Also

- [Always-on AI employee guide](../ai-coding-agents/always-on-ai-employee-guide.md)
- [DeepSeek Harness beyond coding: six plugins](../ai-coding-agents/dsh-six-non-coding-plugins.md)
- [explainer-video](../ai-video-creation/explainer-video.md)

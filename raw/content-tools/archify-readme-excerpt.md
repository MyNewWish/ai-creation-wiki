# tt-a1i/archify — README excerpt

> Source: https://github.com/tt-a1i/archify
> Collected: 2026-12-27
> Published: repository created 2026-04-15; last push 2026-12-27 (README at that commit)

> **Note:** Apache-2.0 licensed, but the README is large (618 lines) and carries sponsor blocks with referral links, so this is an excerpt of the facts the wiki cites; sponsor, referral and image content are dropped. GitHub metadata at collection: 114603 stars, Apache-2.0.

## Facts the wiki cites

- Tagline: interactive and editable diagramming for AI agents — turn ideas, docs or codebases into validated HTML visuals with offline `Shift+E` Direct Edit. Works with Claude Code, Codex, Cursor, Devin and OpenCode; the agent switcher covers `cursor`, `codex`, `claude-code`, `opencode`, `github-copilot` and `devin`.
- Headline features: 10 diagram types; offline Shift+E Direct Edit (7 movable types; Sequence, Timeline and Waterfall keep positions locked); 8 presets (4 hand-drawn); .excalidraw and CLI-only .pptx export; 8-language Diagnosis (incl. Kotlin); archify-action CI drift guard; 10 Viewer locales; one-page answers.
- Ten types: Architecture, Workflow, Sequence, Data Flow, Lifecycle, ERD, Class, Tree, Timeline, Waterfall.
- Install by telling the agent: install Archify by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt. Also `npx skills use tt-a1i/archify@archify --agent codex`; DSH: `dsh plugin --profile web add @tt-a1i/archify-dsh@1.2.0`.
- One-page answers (Explainer): conclusion first, one panel per question, claims cite numbered sources, repository excerpts pinned to a commit; single HTML file, export PNG/WebP/JPG long image or print to PDF. Default `offer` mode.
- Architecture Diagnosis: dependency cycles, coupled modules, complexity hotspots, layer-rule breaks, each linked to source, with a fix task for the agent.
- Story decks and video: Export → Story video records 1080p WebM or MP4 at 60 fps by default. PR walkthrough marks PR changes in a local diagram pack and, with approval, attaches SVGs to a GitHub PR or GitLab MR.
- Output is a self-contained HTML file, viewable without installing Archify.
- Proof Lab: 16 scenarios with receipts for 144 checks.
- Update check: may GET a fixed stable manifest to show an optional reminder; never downloads or installs updates; checks about every 24 hours.
- Out of scope: automatic Mermaid parsing, hosted sharing and a full WYSIWYG drawing suite.

# Context Mode (mksglu/context-mode): README excerpt

> Source: https://github.com/mksglu/context-mode (README.md, default branch)
> Collected: 2026-12-26
> Published: repository created 2026-02-23

> **Note:** Licensed under Elastic License 2.0 (source-available, not OSI open source), so the README is not snapshotted; this excerpt paraphrases the facts the wiki cites, keeping names and numbers. GitHub metadata at collection: 44491 stars, 2926 forks, created 2026-02-23, last push 2026-12-25.

## Facts the wiki cites

- A local plugin that runs a coding agent's file reads, commands and fetches in a local sandbox, keeps the full output in a SQLite index on the machine (one context.db per project under ~/.context-mode), and gives the agent only the part it asks for. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and others.
- Free, including at work; zero telemetry; works offline after install. The README lists four network calls, all started by the user or agent: URL fetch for ctx_index (blocks private and link-local addresses, rechecks at each redirect), a version check for doctor, the upgrade command, and the agent's own install. ctx_purge deletes stored data by session, source or project. ctx_doctor masks secret values before printing.
- Code Mode: the agent writes a short script instead of reading the data; only what the script prints reaches the context.
- Bench of 2026-11-01 on 2.0.0-next.23, median of 5 runs, rows with 10 KB or more of raw output: median 99.4% of output bytes kept out of context across 36 rows. Category medians: Sandbox 99.5%, Retrieval (search replies carry matching text) 77.2%, Batch 93.1%, Externalize 98.3%, Hook redirect 99.8%, Session total 98.8%.
- Example rows: Chrome DevTools snapshot 136,514 B to 463 B; gh issue list (40 issues) 182,943 B to 850 B; git log --stat of 300 commits 164,385 B to 268 B; a 265 KB docs fetch 271,731 B to 439 B.
- Longer sessions: at compaction a snapshot of at most 2,048 B keeps session state; afterwards the agent calls ctx_resume. A scripted session of 40 tool outputs and one compaction made a 442,893 B transcript; the ctx_resume block was 2,019 B.
- Speed: hook overhead 7.5 ms to 12.3 ms per agent; ctx_search 1.62 ms median.
- Slash commands: /ctx-stats, /ctx-doctor, /ctx-upgrade.
- ELv2 lets you use, copy, change and share the code free, including at work; it reserves offering it as a hosted or managed service, circumventing licence-key functions, and removing the licensor's notices.

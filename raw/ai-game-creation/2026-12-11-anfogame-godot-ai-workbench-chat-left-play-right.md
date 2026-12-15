# Godot AI 工作台 AnfoGame：左边对话改游戏，右边立刻试玩

> Source: https://mp.weixin.qq.com/s/pjhGtYvWlyMwdDVAKJ5o7A (WeChat official account: AI愚人众)
> Collected: 2026-12-11
> Published: 2026-12-11

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus one short quote. Read the original at the source link above.

## Scope

Covers the tool only: what it looks like, how to install it, where its limits are. The article's author checked the GitHub repo and official docs but did **not** install or run it; every capability below is the project's own claim (README plus three spec documents in `docs/specs/`).

## Repo facts (GitHub API, 2026-12-10)

- Repo `longjiahui/ai-godot`, MIT, created 2026-11-30, main language TypeScript. Product name AnfoGame is on the README's first line.
- 1 star, 0 forks, 0 issues, 47 commits (11-30 to 12-08), no release or tag, no website link in the repo.
- Single individual author. Only public mention found: the author's own V2EX launch post ("Godot + ai-godot + Cline + sand3d"), 0 comments at the time. No media or blog coverage found.

## Workbench

- Two layers: a **launcher** (multi-project list, silent start of backend services with the window opened later, per-project MCP-auth toggle) and a **workspace** (chat on the left, preview on the right).
- Preview embeds the real game window using the `--wid` flag introduced in Godot 4.4 (same mechanism as the editor's Embed Game). The game process gets the shell window's handle and attaches as an owned top-level window — not on the taskbar, no separate Alt-Tab entry. The README therefore claims visuals, input and feel match running the game directly; it is not a video stream.
- Official feature list: agent edits GDScript, scenes, input maps and project settings; Play/Stop for whole project or one scene; agent runs project tests and iterates on results; multiple parallel sessions per project; image feedback (Cline SDK limits: 5MB per image encoded, 6MB decoded, 8MB per turn; oversized images become placeholder text, per `clineSDK.md`); optional procedural 3D assets (GLB/OBJ/STL) with instant preview; each project shows an MCP address that Claude Code or Codex can use to take over the same project.
- `agent-preview.md` (landed 2026-12-04) defines `snapshot_scene` (scene → PNG), `snapshot_asset` (3D model → PNG), `game_frame` (current running frame). Godot produces blank captures under `--headless`, so rendering needs a process with a renderer; `game_frame` is orchestrated as run → screenshot → stop.
- Stack (DESIGN.md): Electron shell (electron-vite + Vue 3 + TypeScript), launcher and workspace share one bundle; per-project Bun gateway aggregating tools, DB at `.anfogame/gateway.db`; vendored godot-ai submodule pinned at v4.4.2; in-app agent on the lightweight path of Cline SDK 0.2.2, model connections user-configured.

## Install (README, not run by the article's author)

- Requirements: Windows 10/11 64-bit, Git, Node.js 22 LTS+, pnpm 10, Bun 1.4+.
- Commands: install pnpm 10 and bun globally, `git clone https://github.com/longjiahui/ai-godot.git`, `pnpm bootstrap`, `pnpm dev`.
- `pnpm bootstrap`: initialises the godot-ai submodule, installs dependencies, downloads Godot 4.7.2 standard to `tools\godot\` (~82MB, SHA-256 checked, skipped if present; idempotent). Manual fallback: `git submodule update --init vendor/godot-ai`, `pnpm install`, download Godot 4.7.2-stable Windows into `tools\godot\`.
- `pnpm dev` opens the launcher, which is the main window; closing it quits the app.
- First run: create a project from the `minimal-2d` template or register an existing Godot project (first creation runs asset import and a startup smoke test, takes a while); click Start on its row; add a model connection under Settings → 连接 (provider, API key, model).
- Keys stay local, OS-encrypted, in `~/.anfogame/connectors.json`; project config in the project's `.anfogame\`; global config (model connections, MCP, skills) in `~/.anfogame/`.
- 3D assets: install uv, run `pnpm sand3d:setup` once (~300MB runtime download, then idempotent).
- External agents: paste the launcher row's MCP address into Claude Code or Codex; no auth by default, enable per project, effective on next launch.

## Limits

- Windows only — FAQ says macOS/Linux not supported yet because preview depends on native Windows window embedding.
- Very new and tiny: run from source, no installer; support is filing issues with the single author.
- No bundled model: bring your own key, provider and model; no recommended setup or pricing guidance.
- No third-party reports: V2EX, GitHub Issues and two rounds of web search turned up nothing beyond the author's own post.
- Relation to other posts by the same account: a 12-06 piece on Godot + Claude Code testing/MCP/CI ("did the change break anything") vs. this one ("play the change immediately"); a separate 12-06 Mythstead guide splits Godot-with-AI into terminal coding agents, editor plugins and MCP — not covered here.

## Verdict (paraphrased)

AnfoGame shrinks the AI iteration loop from "edit, then go run it" to "see it the moment it's changed" — good for small, feel-driven tweaks. Large structural changes and long-lived projects still need tests and CI; quote: "右边的窗口替不了那件事".

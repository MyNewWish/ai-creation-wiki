# T3 Code

> Sources: T3 Tools, Inc. (pingdotgg), t3code GitHub README, architecture overview and repository metadata, collected 2026-12-10
> Raw: [t3code-readme](../../raw/ai-coding-agents/t3code-readme.md)
> Updated: 2026-12-22

## Overview

T3 Code (pingdotgg/t3code, MIT, TypeScript) calls itself "The open-source control plane for coding agents". It runs the coding agents already installed and signed in on your machine and gives them one interface across desktop, web and phone. You can start a thread at your desk and approve the next step from your phone. It does not resell tokens: it drives your existing subscriptions. As of collection: 96071 stars, 16365 forks; created 2026-02-08; latest release v0.1.15, published 2026-12-08.

## Supported agents

Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and any ACP (Agent Client Protocol) agent. You can switch models mid-thread and let one agent hand a task to another (for example, Claude to Codex). Outside agents can also connect over MCP.

## Features

- **One server, many clients.** Desktop (macOS, Windows, Linux), web (app.t3.codes) and iOS/Android apps all show the same threads.
- **Remote.** Agents can run on any machine. Clients reach them over the local network, Tailscale or T3 Connect.
- **Git built in.** Each thread can get its own worktree. You review the diff, then commit, push and open a PR with one button.
- **Permission modes** and source-control docs ship with the user docs.
- **Performance focus.** The team measures performance and treats "a dropped frame as a bug".

## Install

- **Desktop:** download from t3.codes, or use `brew install --cask t3-code`, `winget install T3Tools.T3Code`, `scoop install extras/t3code`, `yay -S t3code-bin`, Nix, or a `.deb` from Releases.
- **CLI:** the install script adds a `t3` command that starts the server and opens the web app. `npx t3@latest` runs it once without installing.
- **Prerequisite:** at least one agent installed and signed in, such as `claude auth login` or `codex login`.

## Architecture

Execution stays in the environment that owns the workspace. Clients control it over authenticated RPC and never substitute their own filesystem, credentials or machine state.

- **Server (`apps/server`)** owns provider processes, terminals, Git, checkpoints, durable state and project files.
- **Client runtime (`packages/client-runtime`)** shares connection management and domain state across web, desktop and mobile.
- **Contracts (`packages/contracts`)** are the typed wire boundary between independently versioned clients and servers. An authenticated socket does not authorize every method on it.
- **Providers (`packages/provider-*`)** hide each agent's protocol behind an adapter. Orchestration reads capabilities, never provider names.

**Event-sourced orchestration.** An orchestrator serializes commands and decides events without doing I/O. One database transaction commits events, projections, command receipts and outbox effects. An effect worker then runs side effects and feeds the results back as commands. A command acknowledgement therefore means the intent is committed, not that the work is finished. The event log keeps only a bounded replay window, so projections cannot be rebuilt from scratch.

**Checkpoints** use hidden Git refs, so snapshots never add commits to your branch. A revert is rejected before the filesystem is touched if the provider cannot roll back its conversation.

**Desktop isolation.** Native modules never load on the Electron main process startup path. Crash-prone helpers run in child processes or workers with deadlines.

## Licence and forks

The code is MIT, but the T3 Code name, logos and icons are trademarks of T3 Tools, Inc. Public forks must rebrand and say clearly that they are unofficial. Contributions: small focused fixes are preferred, and features need an approved discussion first. The authors say they were inspired by the Codex desktop app, Conductor, Claude Desktop and Cursor Glass.

## See Also

- [AI game creation tools compared](../ai-game-creation/ai-game-creation-tools-compared.md) — game-making toolchains built on the same coding agents (Claude Code, Codex, pi)
- [tibo.dog and pstack](../ai-game-creation/tibo-dog-pstack.md), poteto's MIT skill pack for Cursor and Claude Code
- [OpenBot (CopilotKit)](openbot.md), a self-hostable workspace for scheduled, governed multi-agent work
- [Rattle (Anthropic)](rattle.md), a verified programming language for AI-written code
- [Muse Glimmer 1.5 (Meta)](muse-glimmer-1-5.md): open-weight ~30B coding model run locally with muse-inference and Pi/OpenCode
- [AgentOffice](agent-office.md): visual multi-agent team simulation
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md): poisoned skills.sh packages, the AI-Hulud worm and leaked settings.local.json; how to vet a skill
- [CatBox](catbox.md): local workspace that switches Claude Code, Codex and Antigravity mid-chat, with per-chat UIs

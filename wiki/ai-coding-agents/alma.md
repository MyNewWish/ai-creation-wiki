# Alma (yetone): an open-source agent harness that turns terminal coding agents into chats and pings your phone when they need you

> Sources: 开源星探 (WeChat), "这个 AI Agent 开源仅 2 天猛涨 3.6K Star！一个人、244万行代码、全栈开源！", 2026-12-26; yetone/alma repository metadata, collected 2026-12-26
> Raw: [2026-12-26-alma-agent-harness-open-source](../../raw/ai-coding-agents/2026-12-26-alma-agent-harness-open-source.md)
> Updated: 2026-12-29

## Overview

**Alma** (yetone/alma, **MIT**) is an **agent harness**. It's a GUI for the coding agents you already run (Claude Code, Codex, pi) via the open-source terminal tool **herdr**, and it's also a full agent platform of its own. The independent developer yetone (author of avante.nvim) open-sourced the whole stack on 2026-12-24: desktop, iOS, Android, server and an end-to-end encrypted relay.

**Status at collection:** 6104 stars, 966 forks. The repo holds nearly 1.5万 commits and over 500 incident post-mortems since 2025-08. Builds are free at alma.now; the article cites v0.4.3057.

## What it does

- **"Needs you" first.** Each agent becomes a chat window. Agents waiting on a confirmation **jump to the top and push a phone notification with choice buttons**, so you can approve a command from the subway.
- **Remote control from your phone (beta).** View and operate your desktop from iPhone or Android, with touch-as-mouse, a full keyboard, voice input and cross-device paste. Connections are end-to-end encrypted through Alma's relay, or direct on the same Wi-Fi.
- **A full agent platform of its own:**
  - **Models:** any OpenAI-compatible API, switchable mid-conversation.
  - **Extensions:** Skills and MCP.
  - **Built-in browser:** you can watch it work.
  - **Artifacts** and **local long-term memory** that you can view, edit and delete.
  - **Scheduled routines** and **multi-agent group chat**.
- **Local first.** Chats live in a local database, and API keys go straight to the model providers.
- **Native apps.** The desktop app is in Go (Mygo, not Electron), iOS in Swift 6, Android in Kotlin. The backend is moving from Node.js to Go.

## For creators

- **Long agent builds wait on you.** Game and video projects run long agent jobs that stall waiting for approval. Phone-first approval keeps them moving, as in the [Grinmoon](../game-design-cases/grinmoon.md)-style overnight builds.
- **Multi-agent group chat** suits role-split setups like the [12-role AI wuxia studio](../ai-game-creation/twelve-role-ai-wuxia-studio.md).

## Cautions

- **Remote control is powerful access.** Phone control plus agent approvals is a lot of reach. Keep the relay's end-to-end encryption on, protect the phone, and don't blanket-approve destructive commands from a notification.
- **Young open-source release.** Expect churn during the backend migration.
- **Extensions run code.** Treat Skills and MCP add-ons as code you install; see [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).

## See Also

- [Context Mode](context-mode.md)
- [Open-source Skydive alternatives](skydive-open-source-alternatives.md)
- [Agent Reach](agent-reach.md)
- [12-role AI wuxia studio](../ai-game-creation/twelve-role-ai-wuxia-studio.md)
- [Always-on AI employee guide](always-on-ai-employee-guide.md): no-code scheduled agents with behaviour boundaries
- [dsh-im](dsh-im.md): control DeepSeek Harness from WeChat, Feishu, DingTalk, Slack, Telegram and more; approvals and /steer in chat

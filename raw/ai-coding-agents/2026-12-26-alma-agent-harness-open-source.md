# 这个 AI Agent 开源仅 2 天猛涨 3.6K Star！一个人、244万行代码、全栈开源 (Alma: one developer open-sources a 2.44M-line agent harness)

> Source: https://mp.weixin.qq.com/s/G63I2Tu8MCs1KozdT632ug
> Collected: 2026-12-26
> Published: 2026-12-26 (WeChat account 开源星探)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. GitHub metadata for yetone/alma at collection: 6104 stars, 966 forks, MIT, created 2026-12-24, last push 2026-12-26.

## Facts the wiki cites

- On 12月24日 independent developer yetone open-sourced Alma, an AI agent tool polished for over a year: desktop, iOS, Android, server and an end-to-end encrypted relay, all MIT. Nearly 1.5万 commits and over 500 incident post-mortems since 2025-08; 244万 lines of code; 3.6K+ stars soon after release.
- Alma is an agent harness and the GUI client for the open-source terminal tool herdr: Claude Code, Codex and pi running in terminals become chat windows showing which agent needs you, which finished and which errored.
- It is also a full agent platform: OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter and any compatible API, switching mid-conversation; Skills and MCP; a built-in browser you can watch; Artifacts; local long-term memory you can view, edit and delete; scheduled routines; multi-agent group chat in one workspace; automatic discovery of a local herdr server.
- "Needs you" first: agents waiting for confirmation rise to the top and send a phone notification with choice buttons; approve or reply from the phone.
- Phone remote control of the desktop (iPhone and Android, public beta): touch as mouse, full keyboard, voice input, cross-device paste; end-to-end encrypted via Alma's relay, direct on the same Wi-Fi.
- Local first: chats and threads in a local database; API keys talk directly to model providers.
- Native apps: desktop rewritten off Electron in Go with the Mygo framework; iOS Swift 6 + SwiftUI; Android Kotlin + Jetpack Compose; backend Node.js (SQLite + Drizzle) migrating to Go.
- Downloads at alma.now for macOS, Windows, Linux, iPhone TestFlight and Android APK; version v0.4.3057, free on all platforms. Building needs Go, Node.js 22+ and pnpm 10.
- yetone also made avante.nvim, NextAI Translator, Magpie and Cumora.

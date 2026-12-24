# CatBox (猫窝): a local workspace to switch Claude Code, Codex and Antigravity mid-chat, where every chat grows its own UI

> Sources: guigulaoshi, CatBox GitHub README, SECURITY.md, INSTALL.md and repository metadata, collected 2026-12-22
> Raw: [catbox-readme](../../raw/ai-coding-agents/catbox-readme.md)
> Updated: 2026-12-24

## Overview

CatBox (guigulaoshi/catbox, MIT, JavaScript) is a **local-first desktop workspace** that sits on top of the command-line coding agents you already use. It is very new: at collection it had 24 stars, created 2026-12-20, so treat it as early. It is free, needs no account and has no telemetry. It runs on macOS and Windows (Linux through the browser), and you can reach it from your phone.

There are three ideas:

1. **Switch agents mid-chat.** You can swap between Antigravity, Claude Code, Codex or any ACP agent at the bottom of the same chat. CatBox writes a handoff so the next agent carries on, for example when you hit one vendor's usage limit or want a second opinion.
2. **Every chat grows its own UI.**
   - A trip chat gets an itinerary page with a route map beside it.
   - A video chat gets a draggable timeline.
   - A printables chat gets a live print preview.

   The panel refreshes while the agent works, and scheduled tasks run while you're away.
3. **See everything.** The screen shows what the agent is doing, what it changed, what runs in the background, and how much quota is left.

It is **written to be reshaped by agents, CatBox included.** Ask in a chat for a new tab or layout, and the agent edits CatBox's code, tests the change on a staging copy, and switches over only once it works.

## Templates

There are three ready-made templates, each a separate repo:

- **TravelCat** makes a mobile trip page with daily route maps, booking QR codes, a packing list and a budget.
- **[CupCat](../content-tools/cupcat.md)** is a one-person video studio: edit by chat, record with a teleprompter, **multistream to six platforms** with a merged chat feed, and see all your analytics on one page. Compare [麦田 Maitian](../content-tools/maitian.md).
- **CatMoney** makes printable, double-sided play money for kids.

## Setup

- **Agent-installed.** You tell your usual CLI agent "Install github.com/guigulaoshi/catbox on my computer and make sure it works". INSTALL.md is written for the agent to follow.
- **Requirements.** You need Node.js 22.5+, Git and **at least one signed-in CLI agent** (`claude`, `codex` or Antigravity CLI). The desktop Claude or ChatGPT apps don't count.
- **Services.**
  - The main service runs on 127.0.0.1:4500 and chat on 4501.
  - An Electron shell is built on macOS and Windows.
  - Services don't restart on boot until you open the app.
- **Phone access.** Pair over **Tailscale** on HTTPS port 4502, using a one-time code. There is an Android app; iPhone uses the browser.

## Security model (from SECURITY.md)

- **Agents act without asking by default.** They run commands and change files with your own rights. You can switch on "ask before each step" in the welcome card or in Settings, and should if agents read outside text: **CatBox can't fully prevent prompt injection.**
- **Templates and skills are trusted code.** Installing one is like installing an app, and its pages run with CatBox's origin. See [agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).
- **Data.** Chats and files stay local, and go only to the agent you picked. Keys and sign-ins in `runtime/` are never exported or backed up.
- **Don't port-forward 4502** to the internet; use Tailscale.

## Compared with

- **[T3 Code](t3code.md)** is also a GUI over several coding agents. CatBox's distinguishing features are the mid-chat agent handoff and the per-chat UIs.
- **[AgentOffice](agent-office.md)** runs agents as a company with roles. CatBox is one person's workbench.
- **[OpenBot](openbot.md)** is another local agent shell.

## See Also

- [T3 Code](t3code.md)
- [AgentOffice](agent-office.md)
- [OpenBot](openbot.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)
- [CupCat](../content-tools/cupcat.md): its video-studio template in detail
- [麦田 Maitian](../content-tools/maitian.md)
- [Testing AI agents: 15 eval techniques](agent-eval-techniques.md)
- [Agent reverse-engineering toolchain](agent-reverse-engineering-toolchain.md): REA, reverse-skill and PentAGI, for learning, interoperability and authorised testing

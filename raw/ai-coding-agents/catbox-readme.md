# CatBox README and SECURITY

> Source: https://github.com/guigulaoshi/catbox (README.md and the English half of SECURITY.md at commit 0dbc55920b5c49b8cd502c86bdada7f8b46b62c2, 2026-12-22; stars, licence and dates from GitHub search)
> Collected: 2026-12-22
> Published: unknown

> **Note:** MIT-licensed (Copyright (c) 2026 CatBox contributors). Snapshot with images and HTML markup removed. Repository metadata at collection: 24 stars, JavaScript, created 2026-12-20, last push 2026-12-22. From INSTALL.md (agent-facing install steps, not reproduced): requires Node.js 22.5+, Git and at least one signed-in command-line agent; setup runs `platform/bin/setup.mjs`, starting the main service on port 4500 and the chat service on 4501; on macOS and Windows it then builds an Electron desktop shell.

<h1> CatBox</h1>

**CatBox: build your own AI workspace.**

  
  

- **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one picks up where the last left off.
- **Everything can be customized**: every chat can grow its own UI, and you can even change CatBox itself from a chat.
- **See everything**: what the agent is doing, what it changed, what's running in the background and how much quota is left — all on screen.

Free and open source (MIT), no registration, works on macOS and Windows (Linux runs in the browser), and connects from your phone.

## Quick start

Just send this to your usual CLI agent:

> Install github.com/guigulaoshi/catbox on my computer and make sure it works.

Once installed, it's a regular desktop app (available for both Mac and Windows). Just open it and start using it. Want to connect remotely from your phone? Just ask CatBox on your computer. You'll need at least one signed-in CLI agent installed (Antigravity CLI, Claude Code CLI, or Codex CLI).

## Switch agents mid-chat

  
  

Hit a usage limit on Antigravity, or want Claude to take a second look? No need to start over. Just switch right at the bottom of the current chat. CatBox automatically puts together a handoff so the next agent picks up right where the last one left off.

## Every chat comes with its own UI

  
  

Plan a trip and you get an itinerary page with a route map right next to the chat; edit a video and you get a draggable timeline; make printable play props and you get a live print preview with one-click printing. The interface refreshes live while your agent works, and scheduled tasks keep running on time even when you're away from your desk.

Here are three ready-to-use templates to try:

- **[TravelCat](https://github.com/guigulaoshi/travelcat)**: Tell it where and when you're going, and it builds a mobile-friendly trip page with day-by-day route maps, booking QR codes, a packing list, and a budget.
- **[CupCat](https://github.com/guigulaoshi/cupcat)**: A one-person video studio. Edit by chatting, record with a teleprompter, multistream to six platforms at once with a unified chat feed, and see all your analytics on one page.
- **[CatMoney](https://github.com/guigulaoshi/catmoney)**: Printable play money for kids. Pick the denominations and bank name, get a properly aligned double-sided PDF, print, and cut.

Want to install all three at once? Just tell CatBox:

> Install github.com/guigulaoshi/travelcat, github.com/guigulaoshi/cupcat and github.com/guigulaoshi/catmoney into my CatBox.

## Access from your phone or any browser

  
  

The desktop app is a server running on your own computer. As long as CatBox is open, you can access it from your phone or any browser. Pair once over [Tailscale](https://tailscale.com) and keep using it from anywhere, with no sign-up needed. One phone can connect to multiple computers (like a Mac at home and a Windows PC at work). Android has a dedicated app (just ask CatBox to install it for you), and iPhone, iPad, or another computer can open it straight in the browser.

## Customize it however you like

CatBox is small by design and written so agents can easily reshape it, including CatBox itself. Want a new tab, a custom template, or a different layout? Just ask in the CatBox chat. It edits the code, tests everything on a separate staging copy first, and only switches you over once it works.

[Install guide](INSTALL.md) · [Design](docs/design.md) · [简体中文](README.zh.md) · [MIT License](LICENSE)

---

# Security

## Reporting a vulnerability

Please report security problems privately through GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**. Don't open a public issue for them. We aim to reply within a week and to ship a fix for confirmed problems as soon as we can. Only the latest release gets security fixes.

## What CatBox protects, and what it doesn't

CatBox runs on your own computer. It has no server of its own, no accounts and no telemetry.

| Area | How it works |
|---|---|
| Local service | The main service (`127.0.0.1:4500`) and the chat service (`4501`) listen only on this computer. Requests are checked against DNS rebinding (the `Host` header), cross-site requests (`Origin`, a required `X-Catbox` header on writes) and framing by other sites. |
| Phones and other computers | The HTTPS port `4502` only answers devices you paired (a one-time code or link from this computer) or browsers that signed in with the web-access password you turned on. It isn't open at all until you pair a device or turn web access on. Pairing codes and the password lock out after repeated wrong guesses. Proxied template services (`/svc//`) only reach ports a chat declared, never CatBox's own ports. |
| Agents | Agents act without asking by default: they run commands and change files with the same rights you have in a terminal. You can switch to asking before each step on the welcome card or in Settings. |
| Templates and skills | Installing a template or skill means trusting its code, the same as installing any app. Its pages run with CatBox's origin. Only install ones you trust. |
| Prompt injection | Web pages, comments, live chat and other outside text can contain instructions aimed at your agent. CatBox can't fully prevent this; keep "ask before each step" on if your agent reads untrusted text. |
| Data | Chats, files and history stay in folders on your computer. Chats go only to the agent you picked. Keys and sign-ins live in `runtime/` and are never exported or backed up. Backups go only where you choose (Google Drive or your own folder). |
| Outside services | Your agent's vendor; Google, only if you connect it; OpenStreetMap map tiles and its public routing demo (trip template); the platforms you sign in to (media template); GitHub and package managers when installing tools. |
| Desktop app | Pages run sandboxed with context isolation. Only the main window and this computer's own pages get the app bridge. A remote computer's self-signed certificate must be confirmed by fingerprint the first time. |
| Android app | Plain HTTP is refused except to this phone itself; mixed content is blocked; the computer's certificate is pinned at pairing. Bridge methods that change pairing or turn on debugging need a key that only the paired computer's main page receives. The microphone is only granted to that page. |

## Not covered

- Someone who already controls your computer or your user account.
- A template, skill, agent or MCP server you installed on purpose.
- Exposing port 4502 to the internet through router port forwarding. Use Tailscale instead.

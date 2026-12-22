# OpenBot (CopilotKit)

> Sources: CopilotKit, OpenBot GitHub README and CHANGELOG, collected 2026-12-19; NOTE YANG (WeChat), OpenBot：一个可以自行部署的开源 AI 员工工作台, 2026-12-18
> Raw: [openbot-readme](../../raw/ai-coding-agents/openbot-readme.md); [2026-12-18-openbot-self-hosted-ai-employee-workbench](../../raw/ai-coding-agents/2026-12-18-openbot-self-hosted-ai-employee-workbench.md)
> Updated: 2026-12-22

## Overview

OpenBot is CopilotKit's self-hostable workspace for "AI coworkers" (AI 员工), from the team behind the AG-UI protocol. You create Bots with different roles and give each of them:
- tools;
- a computer of its own;
- scheduled routines.

You then watch, approve and audit what they do. The WeChat post put it at about 1.6 万 GitHub Stars.

The post's example: Shubham Saboo, a Google AI product manager, used Gemini 4 Neon, Google ADK and OpenBot to build, in one day, a three-agent team that reviews his Awesome LLM Apps repo (近 15 万 stars).
- Every Sunday night a project manager agent coordinates the work.
- An engineer agent clones the code, installs dependencies and actually runs the tests.
- A reporter agent writes up the results.
- His Monday review dropped from a full day to 15 分钟 on a board.

## How it is built

- **Frontends:** desktop apps for Mac and Windows that bundle a Docker-based backend, plus web, iOS, Android, Slack and Teams. Web and mobile are in early access.
- **Backend:**
  - runs the workspace API and the built-in Bots;
  - connects external agents and tools;
  - manages each Bot's computer;
  - enforces sign-in, permissions, action policies and audit.
- **CopilotKit Intelligence** adds durable conversations, memory, Automatic Learning and governance. It is separately licensed.
- **Models:** OpenAI, Claude, Gemini, or open models behind an OpenAI-compatible endpoint. The post also mentions using existing ChatGPT and Claude subscriptions; the README does not cover that.
- **Bring your own agent:** any AG-UI endpoint can be a Bot. The repo ships examples for 15 frameworks, including Google ADK, the Claude Agent SDK, CrewAI, LangGraph, Mastra, Pydantic AI and Strands. MCP connects tools.

## Governance features

- **A computer per person:** each person gets a container, with a folder and browser profile for each of their Bots. A Bot can be isolated in its own container, optionally under gVisor. Bots get a shell, not just a browser.
- **One gate for every action:** the gateway checks policy and writes the audit row before anything runs. Policies are written in Cedar and fail closed.
- **Watch and take over:**
  - a live view shows what the Bot sees and runs;
  - when a Bot hits a login wall or a 2FA prompt, a person can take control, and the Bot's actions are refused while they drive;
  - secrets never enter the transcript.
- **Integrations and access:**
  - governed MCP for Google Drive, Notion and web research, with Composio or Arcade brokering a few hundred more apps;
  - single sign-on through Google, Microsoft, Okta, Apple, SAML or OpenID Connect.
- **Routines:** scheduled tasks have a 15-minute floor, a cap of 20 enabled routines, and switch off after ten failures in a row.

## Licensing and the catches

- **Not fully open.** The OpenBot template is MIT and can be forked and white-labelled, but it depends on CopilotKit Intelligence:
  - personal use on a laptop needs a free local licence, which the desktop setup handles;
  - a Kubernetes evaluation needs a free trial licence;
  - production needs a paid licence, which is bundled in OpenBot for Business.
- **Not fully offline.** Fully local operation is possible with a local model, but downloads, account sign-in and licence renewal need internet access. Model costs are separate.
- **A management agent is on by default for team installs** (from the release after v1.1.2):
  - it sends CopilotKit a heartbeat every minute with version and health data, but no conversations or secrets;
  - it can restart workloads on signed commands;
  - `management.enabled=false` turns it off.
- **The quick Kubernetes evaluation uses one shared computer,** where one Bot's command can read another person's files. It is for proof-of-concept only.

## Relevance to creation work

OpenBot is not a creative tool. It is a general agent-ops layer for scheduled, multi-agent jobs. Saboo's repo-review team runs on it, and it could equally host a nightly asset-check or build-and-test routine for a game or video project. The approval and audit model is its distinguishing feature against coding-agent shells such as [T3 Code](t3code.md).

## See Also

- [T3 Code](t3code.md)
- [tibo.dog and pstack](../ai-game-creation/tibo-dog-pstack.md), agent work gated by machine checks
- [OpenTV / OpenDesign TV](../ai-video-creation/opentv.md), another workspace that coding agents drive
- [Muse Glimmer 1.5 (Meta)](muse-glimmer-1-5.md): open-weight ~30B coding model run locally with muse-inference and Pi/OpenCode
- [AgentOffice](agent-office.md): pixel-art office where local LLM agents assign tasks and hire teammates
- [CatBox](catbox.md): local workspace that switches Claude Code, Codex and Antigravity mid-chat, with per-chat UIs

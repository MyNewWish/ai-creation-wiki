# OpenBot (CopilotKit/OpenBot) — README excerpt

> Source: https://github.com/CopilotKit/OpenBot (README.md and CHANGELOG.md at commit 63472ceb7da3de78a0b5598ad32a64be98d6a09a, committed 2026-12-19)
> Collected: 2026-12-19
> Published: Unknown

> **Note:** MIT-licensed template (Copyright (c) 2026 CopilotKit). The README is ~58 KB, so this file keeps an excerpt of facts, paraphrased, with names and numbers verbatim. Repository facts from the clone: 15 `agent-*` example folders (adk, ag2, agno, antigravity, claude-sdk, crewai, langgraph-agui, langgraph-ts, langroid, llamaindex, mastra, microsoft, pydantic-ai, strands, strands-harness); latest CHANGELOG version 1.3.0; Helm charts referenced at v1.2.13. Star count not collected.

## Facts

- Tagline: "AI coworkers. Ready for the enterprise." A modular, self-hostable workspace for AI coworkers: choose your models, bring your agents, own your infrastructure. From CopilotKit, creators of AG-UI.
- Frontends: Mac (Apple silicon and Intel) and Windows desktop apps that bundle the frontend and a Docker-based backend; web, iOS, Android, Slack and Teams (web/mobile in early access).
- Models: OpenAI, Claude, Gemini, or open models through an OpenAI-compatible endpoint, hosted or on your own infrastructure.
- Agents: built-in Bots run in the OpenBot server; existing agents connect through AG-UI from any execution platform. Any AG-UI endpoint can be a Bot. MCP connects tools.
- Three parts: OpenBot frontends; OpenBot backend (workspace API, built-in Bots, external agents and tools, Bot computers, identity, permissions, action policies, audit); CopilotKit Intelligence (durable conversations, memory, Automatic Learning, governance), separately licensed.
- Licensing: the application template is MIT. Intelligence needs a free local licence for personal use on a laptop (desktop setup handles it), a free trial licence for Kubernetes evaluation, and a production licence for Kubernetes production (included in OpenBot for Business). Fully local operation is possible with OpenBot, Intelligence and a local model, but initial downloads, account sign-in and local licence renewal need internet access.
- Kubernetes: Helm charts `openbot-bundle` (OpenBot plus Intelligence) and `openbot`; evaluation install requests about 3.15 vCPU. The evaluation runs shared computers where one Bot's command can read another person's files — proof of concept only.
- From the release after v1.1.2 a CopilotKit management agent is installed by default; with a team licence it sends a heartbeat every minute (version, image digests, migration, pod readiness, upgrade state; no conversations or secrets) and can restart workloads and write support bundles on signed commands. It can be disabled with `management.enabled=false`.
- Run from source: Docker, Bun 1.4+, a CopilotKit account (free plan covers local Intelligence), and a model key.
- Personal Edition starts with one assistant on your computer. The team template ships two Bots, General Assistant and Knowledge (answers from connected company documents with citations); more from YAML examples such as Meeting Follow-ups.
- Features: a computer (container) per person with a folder and browser profile per Bot, optional gVisor; shell access through the same gate; a gateway that evaluates policy and writes the audit row before any action; Cedar policies, fail closed; live view of what a Bot sees and runs; take-over when a Bot hits a login wall or 2FA; secrets kept out of transcripts; governed MCP (Google Drive, Notion, Parallel, Exa, Firecrawl, Composio or Arcade for a few hundred apps); skills invoked with `/`; SSO via Google, Microsoft, Okta, Apple, SAML or OpenID Connect; readable audit trail; routines with a 15-minute floor, a cap of 20 enabled routines, and auto-disable after ten failures in a row.

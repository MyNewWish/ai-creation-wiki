# AgentOffice (harishkotra): self-growing AI teams in a pixel-art office

> Sources: Harish Kotra, agent-office GitHub README, collected 2026-12-22; 随野录 (WeChat), "AI Agent 开始自己组公司", 2026-09-26
> Raw: [agent-office-readme](../../raw/ai-coding-agents/agent-office-readme.md); [2026-09-26-agentoffice-ai-agents-form-their-own-company](../../raw/ai-coding-agents/2026-09-26-agentoffice-ai-agents-form-their-own-company.md)
> Updated: 2026-12-22

## Overview

AgentOffice (harishkotra/agent-office, MIT) is a browser-based **pixel-art office where LLM agents work as a team**. As of collection it had 449 stars and was created 2026-02-25.

In the office, agents:

- walk to desks and talk to each other;
- create and assign tasks;
- run sandboxed JavaScript, search the web and take notes;
- **hire new team members** (interns, developers, designers) on their own.

The demo starts with two agents, Alice (Engineer) and Bob (PM). It runs **100% locally on Ollama** (default `llama3.2`), and any OpenAI-compatible API can be swapped in.

The project credits [pablodelucca/pixel-agents](https://github.com/pablodelucca/pixel-agents) (MIT) as its inspiration and vendors it in the repo.

## How it works

1. Each agent runs a Perceive → Think → Act loop about **every ~15 s**.
2. The LLM returns `{ thought, action, target, toolCall }`.
3. The server carries out the action: `move`, `talk`, `use_tool` or `hire_agent`.
4. **Colyseus** syncs state to every connected browser. Phaser.js draws the office, and a React overlay adds Chat, TaskBoard, Inspector, SystemLog and LayoutEditor.

**Memory.** Memory is stored in SQLite with importance scoring. Recall is semantic, using Ollama embeddings and cosine similarity, and memories survive server restarts.

**Personalities.** Personalities use Big Five traits (openness, conscientiousness, extraversion, agreeableness, neuroticism), which the README says directly shape behaviour.

**Packages.** The code is split into `core`, `adapters`, `server`, `ui` and `cli` (`create-agent-office`, `add-agent`).

**Deployment.** Docker Compose starts the server (port 3000), the UI (port 80), Ollama with GPU, and Redis.

## Why it is interesting

- **Visible collaboration.** The WeChat post's point is that most multi-agent frameworks are prompts calling each other out of sight. Here you watch an agent walk to a desk, chat with a colleague or welcome a new hire. The post argues this makes it a tool for studying how AI teams actually cooperate. It sees a shift "from single agent to Agent Organization": humans set goals and check results, while a small agent team does research, coding, design and review.
- **A game NPC engine.** The README lists "Game NPC Engine" among its suggested uses, next to a classroom, a hospital and a startup simulation. The mix of a tile office, a think loop, memory and personality traits is the classic generative-agents town in a small, forkable form.

## Caveats

- It is a demo-scale project. Its roadmap has voice mode, GitHub PR integration, Slack/Discord, multiple floors and plugins, all still unchecked.
- The README's clone command names a different GitHub user (`AjStraworern/agent-office`) from the repo it sits in. Clone `harishkotra/agent-office`.
- Agents that run code and search the web on their own on a ~15 s loop will burn tokens on a paid API. Ollama keeps it free but limited to small local models.

## See Also

- [OpenBot (CopilotKit)](openbot.md): self-hostable AI-coworker workspace
- [T3 Code](t3code.md): control plane for coding agents
- [Pixel art games with AI](../ai-game-creation/pixel-art-games-with-ai.md)
- [CatBox](catbox.md): local workspace that switches Claude Code, Codex and Antigravity mid-chat, with per-chat UIs
- [Testing AI agents: 15 eval techniques](agent-eval-techniques.md)

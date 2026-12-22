# AI Agent 开始自己组公司 (AI agents start forming their own company)

> Source: https://mp.weixin.qq.com/s/TsJmV5LQsIy5J3eo836XSQ
> Collected: 2026-12-22
> Published: 2026-09-26 (WeChat account 随野录)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases its text in English, keeping names and numbers. Images (5) were not transcribed.

## Facts the wiki cites

- AgentOffice is a pixel-art multi-agent virtual office: agents walk around, go to their desks, talk to each other, take tasks, search the web, run code and keep notes; agents can even hire new interns, developers or designers themselves.
- Each agent has its own LLM, role, personality and memory, and runs a periodic Perceive → Think → Act loop; the model outputs thought, action, target and toolCall, and the server carries out the move, chat, tool call or hire.
- Runs fully locally through Ollama by default; OpenAI-compatible APIs also work. Long-term memory is stored with SQLite and embeddings, so past tasks and conversations survive a server restart.
- Teams change over time: it may start with only a product manager and an engineer; the PM creates tasks, and when agents find they are short-handed they hire more, growing into a small team with product, engineering and design roles.
- The author's contrast: many multi-agent frameworks are a few prompts calling each other in the background, invisible to the user; AgentOffice makes the collaboration observable, which suits research into how AI teams actually cooperate.
- Also listed: sandboxed JS execution, web search, file reading, a TaskBoard, a system activity log and semantic memory search.
- The author's view: in future we may use not one AI assistant but a small team of agents (research, code, design, review), with humans defining goals and accepting results; "from single agent to Agent Organization".

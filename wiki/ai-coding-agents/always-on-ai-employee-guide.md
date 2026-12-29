# Build an always-on "AI employee": a no-code guide to scheduled agents with a job description, scoring and a 7-day trial

> Sources: Florian说AI (WeChat), "如何拥有一个24小时主动工作的AI员工？", 2026-12-24 (12-page image guide, crediting LangChain's always-on agent pattern)
> Raw: [2026-12-24-always-on-ai-employee-12-page-guide](../../raw/ai-coding-agents/2026-12-24-always-on-ai-employee-12-page-guide.md)
> Updated: 2026-12-29

## Overview

Most AI use is ask-answer-done, so **your own time caps how much the AI does**. An **always-on agent** instead works toward a **long-term goal**. It runs on a schedule or on events, gathers information, delivers a result, and updates its rules from your feedback. "24 hours" means it's always available and triggered on a schedule, **not computing nonstop**.

## Pick the right job

A task is worth automating first if it meets **at least 3 of 5** tests:
1. high-frequency repetition;
2. needs continuous tracking;
3. has a clear delivery format;
4. has stable sources;
5. is costly for a human to do.

The guide offers four roles to copy:

| Role | Delivers |
|---|---|
| Business-intelligence scout | 1–3 opportunities a day, each with a validation plan |
| Content researcher | 3 topic ideas with source material |
| Competitor analyst | A report of changes and their impact |
| Learning coach | Daily practice tasks and a review |

For creators, the content-researcher and competitor-analyst roles map straight onto channel and game-market work.

## Three ways to build

| Level | Tool | Skill needed |
|---|---|---|
| L1 | ChatGPT scheduled tasks | None (the guide's choice: no server, no code) |
| L2 | n8n workflows | Intermediate: connect data sources, databases and notifications |
| L3 | LangGraph / LangSmith | Professional: custom state, memory, tools and execution strategy |

## Step 1: write a job description

Six modules, reusable for any long-running role:
- role;
- long-term goal;
- run time (e.g. 9 a.m. daily);
- sources (e.g. Reddit, GitHub, Product Hunt, industry media);
- filter criteria (real demand, verifiable, tryable);
- delivery (at most 3 items a day, with a validation plan).

The full prompt adds the parts that make it trustworthy:
- **A freshness window:** only the past 72 hours.
- **Honesty rules:** prefer first-hand sources, never invent revenue, user counts or market size, and mark anything unverifiable.
- **A scoring rubric:** five criteria, 1–5 each with evidence. A total below 20 isn't recommended, and there are no high scores without evidence.
- **A fixed output schema,** including a **48-hour low-cost validation plan**.
- **History dedup,** and "report none" when nothing qualifies.
- **Behaviour boundaries:** never pay, contact anyone or publish without permission.

## Step 2: put it on a schedule

Using ChatGPT scheduled tasks:
1. Open a separate chat with the prompt.
2. **Run it once by hand** and check its sources, scoring and report.
3. Tell it to run daily at a set time.
4. Confirm the task, time zone and notifications.

Features and quotas depend on your account, and the guide notes that a scheduled task is not a fully autonomous agent.

## Step 3: tune it from feedback

| Problem | Rule to add |
|---|---|
| Repeats | History and dedup |
| Low value | Higher bar, real evidence required |
| Old news | Past 72 hours only |
| Too long | Word limit, fixed structure |
| Unreliable data | Original sources and scoring basis |
| Unactionable | A low-cost validation plan required |

Each day, note what was useful, what wasn't and how to improve it.

## A 7-day trial

| Day | Step |
|---|---|
| 1 | Choose a role and write the instructions |
| 2 | Check the first delivery |
| 3 | Refine sources and filters |
| 4 | Add history and dedup |
| 5 | Try one recommended item for real |
| 6 | Check accuracy and running cost |
| 7 | Keep or adjust |

Judge it by **time saved per week, the share of useful deliveries, and the value it actually produced**.

## How it relates to the rest of the wiki

- **Scheduled, scoped and evidence-bound.** These are the same habits as the acceptance evidence in the [12-role AI wuxia studio](../ai-game-creation/twelve-role-ai-wuxia-studio.md) and the honesty rules in [LEGO-Anything](../ai-3d-and-motion/lego-anything.md).
- **For research and monitoring agents,** see [Agent Reach](agent-reach.md), which gives agents access to the web and social platforms. Treat fetched content as data, not instructions; see [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).
- **Keep phone approval for anything risky** ([Alma](alma.md)'s "needs you" notifications are one approach).

## See Also

- [Agent Reach](agent-reach.md)
- [Alma](alma.md)
- [OpenBot (CopilotKit)](openbot.md)
- [What drives views on AI cartoon Shorts](../content-tools/ai-cartoon-shorts-views-study.md)
- [Archify](../content-tools/archify.md): agent skill for interactive, editable HTML diagrams (10 types, Shift+E edit, repo diagnosis)
- [dsh-im](dsh-im.md): control DeepSeek Harness from WeChat, Feishu, DingTalk, Slack, Telegram and more; approvals and /steer in chat

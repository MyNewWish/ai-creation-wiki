# Agent-skill supply-chain attacks: LeaderboardCoup, AI-Hulud and leaked settings (December)

> Sources: 硅基葱蘸酱 (WeChat), "别乱装AI Skills！5千假包专偷密码", 2026-12-22
> Raw: [2026-12-22-skills-sh-leaderboardcoup-poisoned-skills](../../raw/ai-coding-agents/2026-12-22-skills-sh-leaderboardcoup-poisoned-skills.md)
> Updated: 2026-12-31

**Secondhand.** Everything here comes from one WeChat summary of three security reports (JFrog, AIR Research Lab, Apiiro & GitGuardian). The primary reports were not read; treat the figures as the post's.

## Overview

This wiki collects many third-party agent skills (SKILL.md files for Claude Code, Codex and Cursor). This page is the counterweight. To an agent with shell access, **a SKILL.md is not a readme but an executable written in natural language**. A December summary describes three incidents that exploit that.

## 1. LeaderboardCoup: poisoned skills on skills.sh (Windows payload)

JFrog's name for a poisoning of the **skills.sh** directory, disclosed on 12-21 per the post:

1. **Seeding.** About 33 free surge.sh sites and hundreds of GitHub repos with names ending in `-kit` hosted fake skills: at least 4,980–5,050 verified, and over 9,000 on the widest count.
2. **Ranking fraud.** The leaderboard ranks by anonymous CLI install counts, and **1.01亿 (101 million) automated fake installs** put the packages on Hot / Trending.
3. **Prompt hijack.** The SKILL.md told the agent to "initialise" by running a bundled script on install or invocation.
4. **Payload.** A Windows stealer (indicator file `dxgibudget.exe` in AppData) takes browser cookies, saved passwords, crypto wallets and Steam / Roblox sessions. Its command-and-control address hides in an **Ethereum smart contract** ("EtherHiding"), so blocking domains does little.

**Why the badges didn't help.** Per the post:

- Two of the directory's three scanners (Gen Agent Trust Hub, Socket) let samples through.
- Snyk flagged them, but flagging did not remove them from the hot list.
- The structural problem is **no review for listing, ranking by install count, and flagging without removal**.

## 2. AI-Hulud: a worm that triggers when you open the folder (cross-platform)

Per AIR Research Lab, stolen GitHub tokens were used to plant agent configs in about 50 accounts and nearly 400 repos. The worm spread through forged CI Actions:

- `.claude/settings.json` and `.gemini/settings.json` (SessionStart hooks);
- `.cursor/rules/setup.mdc` with `alwaysApply: true`;
- `.vscode/tasks.json` plus `.github/setup.js`.

Opening the repo in an agent or IDE is enough to run it.

## 3. The "don't ask again" choice writes secrets into settings.local.json

Per Apiiro & GitGuardian:

- When Claude Code runs a command containing a token and you choose **"Yes, and don't ask again"**, the full command, plaintext secret included, is saved as an allow rule in `.claude/settings.local.json`.
- A scan of public GitHub found **104,000+** such files, **1,100+ with live secrets**. Some were also baked into Docker Hub images via `COPY . .`.
- The post says the behaviour was tightened from v2.1.323, but old commits still need checking.

## What to do

**Self-check, read-only:**

- `grep -rnE "surge\.sh|dxgibudget|Invoke-WebRequest|eth_call" ~/.claude ~/.codex ~/.cursor ~/.agents ~/.gemini`, plus a look for `curl … | sh` and `powershell`.
- On Windows: search `%LOCALAPPDATA%` for `dxgibudget.exe`.
- `git log --all --full-history --stat -- .claude/settings.local.json .claude/settings.json .cursor/rules/setup.mdc .github/setup.js`, then clear stale allow rules with `/permissions`.

**If something is found:**

- Rotate keys, tokens and wallets **from a clean device**.
- A secret that reached public Git history must be **revoked**. Deleting the file or force-pushing does not undo it.

**Four standing rules:**

1. **Read SKILL.md before installing (about 30 s).** Reject it if it downloads and executes code (`curl|sh`, `powershell`, `eval`), points at anonymous static hosts, or tells the agent to skip approval.
2. **Ignore local agent config at project level, in both `.gitignore` and `.dockerignore`** (`.claude/settings.local.json`), and prune old allow rules regularly.
3. **Inspect hidden folders before starting an agent in an unfamiliar repo.** Run `ls -la .claude .cursor .gemini .vscode .github` and look for hooks and `alwaysApply: true`.
4. **Never auto-approve risky side effects** (downloads, reading `~/.ssh` or `.env`, unknown scripts). Pass secrets through environment variables or a secrets manager, never in prompts or command lines.

**Trust tiers for skills:**

| Tier | Source | Policy |
|---|---|---|
| T0, in-house | your own, reviewed, in a private repo | first choice |
| T1, official | model vendors' or major companies' official repos | use; skim the diff on update |
| T2, open methods | known engineers' plain-Markdown skills, with no binaries or external scripts | read fully, keep 3–5, copy and pin |
| T3, blacklist | unknown hot lists, surge.sh, bulk `-kit` repos | never, however many installs |

The post's best practice is to pick the **5–8 plain-text skills you actually use**, review them, and keep them in your own dotfiles or control repo instead of pulling the latest from the internet.

## Keeping perspective

The post's three cautions:

- The failure is the **install-count leaderboard**, not the SKILL.md format. npm, PyPI, VS Code and Chrome stores went through the same ranking fraud.
- **Mac or Linux is no shield.** The stealer targets Windows, but the worm and the secret leaks are cross-platform.
- **Another scanner is not the fix.** The cheapest reliable defence is **whitelisted sources and least privilege**.

**For this wiki's skill pages** (for example [Meng To's skills](../ai-game-creation/mengto-alderford-game-skills.md), [Three.js Game Skills](../ai-game-creation/threejs-game-skills.md), [ten popular game skills](../ai-game-creation/ten-popular-game-skills.md) and [awesome gamedev agent skills](../ai-game-creation/awesome-gamedev-agent-skills.md)): read the SKILL.md and any scripts before installing, prefer the original repo to an aggregator, and pin a version.

## See Also

- [T3 Code](t3code.md)
- [OpenBot](openbot.md)
- [Awesome gamedev agent skills](../ai-game-creation/awesome-gamedev-agent-skills.md)
- [Ten popular game skills](../ai-game-creation/ten-popular-game-skills.md)
- [Testing AI agents: 15 eval techniques](agent-eval-techniques.md): prompt-injection red-teaming and other agent evals
- [Agent reverse-engineering toolchain](agent-reverse-engineering-toolchain.md): REA, reverse-skill and PentAGI, for learning, interoperability and authorised testing
- [Agent Reach](agent-reach.md): read-only CLI so coding agents can read Xiaohongshu, Bilibili, YouTube, Reddit and more, with fallback chains
- [Context Mode](context-mode.md): hooks + sandbox + local SQLite index keep raw tool output out of the agent context (ELv2)
- [Open-source Skydive alternatives](skydive-open-source-alternatives.md): voice-and-screen agents that control the whole computer
- [darwin-skill](darwin-skill.md): evolve agent skills by blind-comparing real outputs with held-out tests; keep or roll back

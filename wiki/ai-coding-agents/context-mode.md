# Context Mode: keep raw tool output out of a coding agent's context window

> Sources: mksglu/context-mode README and repository metadata, collected 2026-12-26; 冰河技术 (WeChat), "这个GitHub标星44.5K+的开源神器，能让AI Agent节省98%的Token", 2026-12-26
> Raw: [context-mode-readme-excerpt](../../raw/ai-coding-agents/context-mode-readme-excerpt.md); [2026-12-26-context-mode-saves-98-percent-tokens](../../raw/ai-coding-agents/2026-12-26-context-mode-saves-98-percent-tokens.md)
> Updated: 2026-12-26

## Overview

Context Mode (mksglu/context-mode) is a local plugin, an **MCP server plus hooks**, for Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Cursor and other agents. It enforces one rule: **raw tool output stays out of the context, and only processed results go in.**

Long agent sessions degrade because big tool results fill the window: a browser snapshot, twenty issues, a log file. Then compaction drops older turns, and the agent forgets what it changed and what you told it.

**Status at collection:** 44491 stars, 2926 forks, created 2026-02-23, last push 2026-12-25. **Licence: Elastic License 2.0**, which is source-available but not open source. It's free to use, change and share, including at work, but you may not offer it as a hosted service.

## How it works

- **Code Mode: script, don't read.** Instead of reading data into the context, the agent writes a short script that runs in a local sandbox, and only what it prints comes back. The article's example: counting lines in fifty TypeScript files took 47 reads and about 700 KB of context before, and about 3.6 KB as a script.
- **Hooks route the calls.** A large Read, curl or WebFetch is redirected to the sandbox or to the local index. Without hook support, as on Zed, it can only ask the model nicely, and the project itself puts that at about 60% as effective.
- **A local index you search.** The full output goes into a per-project SQLite database under `~/.context-mode`. The agent searches it and gets back snippets around the match. The search combines stemming and trigram matching with typo correction.
- **Surviving compaction.** Edits, git operations, task state, errors and your decisions are recorded locally. At compaction it keeps a snapshot of at most 2,048 B; afterwards the agent calls `ctx_resume` and retrieves the rest on demand.
- **Guards against search loops.** The same URL isn't refetched within 24 hours. Searches are throttled: after a few, results shrink, and a later one is blocked to push the agent to batch calls.

## The numbers

The README's bench is dated 2026-11-01. It measured rows with 10 KB or more of raw output and kept a **median 99.4% of output bytes out of the context** across 36 rows. For example:
- a Chrome DevTools page snapshot went from 136,514 B to 463 B;
- `git log --stat` of 300 commits went from 164,385 B to 268 B.

**Search replies save least, 77.2%,** because they carry the matching text. In a scripted 40-call session with one compaction, the 442,893 B transcript resumed from a 2,019 B block.

The WeChat article quotes an older table: a whole session went from 315 KB to 5.4 KB, and usable session length grew from about half an hour to about three hours.

## Install

In Claude Code:

```
/plugin marketplace add mksglu/context-mode
/plugin install context-mode@context-mode
```

Restart, run `/context-mode:ctx-doctor` to check the setup, and use `/context-mode:ctx-stats` to see the savings.

## Privacy

- **Everything stays local.** There's no telemetry, and it works offline after install. The README lists every network call, each started by you or the agent: URL fetches (which block private addresses), a version check, upgrades and the install itself.
- **Your permission rules still apply.** The sandbox inherits them: if `sudo` is denied in Claude Code, it's denied in the sandbox.
- **You can delete the data.** `ctx_purge` deletes stored data by session, source or project.

## Caveats

- **98–99% is a best case.** It applies to big raw data where you only need a conclusion, such as logs, page fetches and bulk research. Everyday small reads and edits save little, so whole-session savings will be lower.
- **Search can miss things.** Showing only snippets can silently drop the one line that mattered. For security audits or production debugging, weigh that against reading the full output.
- **Discount the marketing.** Badges claiming use at big tech companies can't be verified. The Hacker News front page (500+ points) was real.
- **Check the licence.** ELv2 isn't MIT or Apache, so check it before rolling it out at a company.
- **It hooks every tool call.** As with any agent plugin, read what it runs; see [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).

## Why it matters for creative work

Long agent builds pay mostly for **re-reading**. The [Grinmoon](../game-design-cases/grinmoon.md) fighting game reportedly burned 140亿 tokens, mostly agents re-reading the project. Keeping raw output out of context is the cheapest lever on that bill.

## See Also

- [Agent Reach](agent-reach.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)
- [Grinmoon](../game-design-cases/grinmoon.md)
- [Alma](alma.md): open-source agent harness; terminal agents as chats, phone approvals

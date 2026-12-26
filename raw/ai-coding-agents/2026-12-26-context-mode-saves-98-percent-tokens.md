# 这个GitHub标星44.5K+的开源神器，能让AI Agent节省98%的Token (This 44.5K-star tool saves AI agents 98% of tokens)

> Source: https://mp.weixin.qq.com/s/5W-FBzDh0cIY0EJHfocDoQ
> Collected: 2026-12-26
> Published: 2026-12-26 (WeChat account 冰河技术)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Its benchmark table appears to come from an earlier version of the project's README than the one excerpted on 2026-12-26.

## Facts the wiki cites

- Problem: after about thirty minutes in Claude Code or Cursor the agent forgets edits and repeats questions because raw tool output fills the context (a Playwright snapshot over 50 KB, twenty GitHub issues near 60 KB, an access log 45 KB); compaction then drops older turns and is lossy.
- Context Mode is an MCP server plus a set of hooks with one rule: raw data doesn't enter the context, only processed conclusions do. Counting lines in fifty TypeScript files used to take 47 Read calls and about 700 KB of context; in the sandbox the agent writes a script and only console.log output returns, 3.6 KB. The sandbox supports over ten languages including JavaScript, TypeScript, Python, Shell, Go and Rust. Hooks intercept every tool call and route it.
- Session events (file edits, git operations, task state, errors, user decisions) go into a local SQLite database; at compaction it snapshots and later retrieves relevant items by full-text search: stemming plus trigram matching merged by reciprocal rank fusion, proximity reranking, and Levenshtein correction (kuberntes to kubernetes). The same URL is not refetched within 24 hours. Progressive throttling: searches 1–3 normal, 4–8 fewer results with a warning, the 9th blocked to force batch calls.
- The article's benchmark table: Playwright snapshot 56.2 KB to 299 B (99%); GitHub Issues × 20 58.9 KB to 1.1 KB (98%); access log 500 lines 45.1 KB to 155 B; React docs 5.9 KB to 261 B (96%); git log 153 commits 11.6 KB to 107 B; test output 30 suites 6.0 KB to 337 B (95%); repo research subagent 986 KB to 62 KB (94%). Whole session 315 KB to 5.4 KB; usable session length from about half an hour to about three hours.
- Install in Claude Code: /plugin marketplace add mksglu/context-mode, then /plugin install context-mode@context-mode; restart and run /context-mode:ctx-doctor; /context-mode:ctx-stats shows savings. Supports 17+ clients. With hooks it's hard interception; on platforms without hooks (such as Zed) it relies on prompting, which the project itself says is about 60% as effective.
- Privacy: fully local, no telemetry or cloud sync; the sandbox inherits existing permission rules (if sudo is denied in Claude Code, it's denied in the sandbox).
- Caveats: 98% is a best case for large raw data where only a conclusion is needed; everyday small Read and Edit calls save little. Retrieval instead of full text can silently miss the key line, a trade-off for security audits and production debugging. Claims of use by Microsoft, Google and Meta staff come from unverifiable badges; the Hacker News #1 (500+ points) was real. Licence is Elastic License 2.0, not MIT or Apache; check with legal before enterprise use.

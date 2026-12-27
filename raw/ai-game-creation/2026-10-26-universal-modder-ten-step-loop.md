# universal-modder让agent 给 PC 游戏做 MOD (universal-modder: agents that mod PC games)

> Source: https://mp.weixin.qq.com/s/5R6Kw26EQHmWUqtS9vAELQ
> Collected: 2026-12-27
> Published: 2026-10-26 (WeChat account AI深思智汇; image post with caption; the author says facts were checked against the GitHub API, README and repo structure on 2026-10-07)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption in English, keeping names and numbers. Images were not stored.

## Facts the wiki cites

- The barrier to modding has always been reading someone else's engine; rehan-remade/universal-modder splits the job into skills, tools and a knowledge base so any AI coding agent can mod a PC game you own.
- Fixed ten-step loop: search the knowledge base for precedent; recon the engine and version; set up a safe lab (back up saves first); read the actual code; build a minimal working slice; generate art, 3D and sound with fal; verify in the real game; record; package; write a field note for the next agent. knowledge/ stores these field notes, precise to version and engine facts.
- Supports Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode; install with `npx skills add https://github.com/rehan-remade/universal-modder`.
- Assets default to fal (needs an API key), or swap in local ComfyUI.
- Prerequisites: a game you own, Python 3.10+ and ffmpeg. The contribution rules say no game files, no decompiled dumps, no cheats. MIT licence, Python, about 34 MB, created 2026-09-30.
- Suits people who own a game and want an agent to take over repetitive work.

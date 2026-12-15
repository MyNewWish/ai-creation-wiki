# AI Knowledge Wiki — AI video, game and 3D creation

A curated, LLM-maintained knowledge base about **making videos, games, 3D and voice content with AI**: open-source tools, agent skill packs, studios, pipelines and the models behind them.

It follows Andrej Karpathy's "LLM wiki" pattern: source material is collected once into `raw/`, and an LLM agent (Claude Code) compiles it into cross-linked, sourced articles in `wiki/`. Every article cites the raw file it was built from, so claims can be checked.

**Start here → [`wiki/index.md`](wiki/index.md)**

## Topics

| Topic | What's in it |
|-------|--------------|
| [AI video creation](wiki/index.md#ai-video-creation) | Short-drama and comic-video workbenches, AI avatars, agentic video pipelines, desktop studios, the MiniMax H3 open-weight model, plus a side-by-side comparison of 19 tools |
| [AI game creation](wiki/index.md#ai-game-creation) | Tools and skill packs that turn coding agents (Claude Code, Codex, …) into game developers: Godot / Unreal / Three.js bridges, game studios, effects, modding |
| [AI 3D and motion](wiki/index.md#ai-3d-and-motion) | Image-to-3D, scan-to-3D, code-built 3D models, Blender automation, motion generation and retargeting |
| [Speech and voice](wiki/index.md#speech-and-voice) | Local speech AI: TTS, voice cloning, full-duplex dialogue models |
| [Interactive learning](wiki/index.md#interactive-learning) | Interactive, often 3D, browser-based teaching materials and tools to build them |
| [AI coding agents](wiki/index.md#ai-coding-agents) | Clients and control planes for running coding agents |
| [Content tools](wiki/index.md#content-tools) | Collecting, monitoring and publishing social-media content |
| [Game engines](wiki/index.md#game-engines) | Engines, runtimes and editors |
| [Open-source games](wiki/index.md#open-source-games) | Catalogues of open-source games and re-implementations |

Each topic has a **"…compared"** article where one exists — the quickest way to pick a tool.

## Layout

```
wiki/         compiled articles (what you want to read)
  index.md    table of contents with one-line summaries
  log.md      append-only log of every ingest
raw/          source snapshots (READMEs, articles) the wiki is built from — never edited
.claude/skills/karpathy-llm-wiki/   the agent skill that maintains the wiki
docs/agents/  conventions for agents working in this repo
CLAUDE.md     instructions for Claude Code
```

## Using it

- **Read**: browse [`wiki/index.md`](wiki/index.md) on GitHub, or open the folder in Obsidian or any Markdown viewer.
- **Ask questions**: open the repo in [Claude Code](https://claude.com/claude-code) and ask, e.g. *"What do I know about turning a script into a short drama?"* The `karpathy-llm-wiki` skill answers from the wiki and cites articles.
- **Add sources**: in Claude Code, *"add https://github.com/owner/repo to the wiki"*. The skill saves a snapshot to `raw/`, writes or updates articles, the index and the log.
- **Lint**: *"lint the wiki"* checks broken links, missing sources and stale entries.

## Caveats

- Facts (stars, versions, licences, features) are **as of the collection date** shown at the top of each article. Projects in this space move fast — check upstream before relying on them.
- Articles are written by an LLM from the sources and reviewed lightly. Errors are possible; issues and corrections are welcome.
- Listing a project is not an endorsement. Several articles flag licence restrictions (non-commercial, source-available, region-restricted) and security caveats — read them.

## Contributing

Issues and pull requests are welcome: corrections, new sources to ingest, or new topics. When adding content, please go through the skill (so `raw/`, the article, `index.md` and `log.md` stay in sync) and keep the source link for every claim.

## License

- **Original content** (everything in `wiki/`, `docs/`, and this repo's own files) — [MIT](LICENSE), © 2026 Canhua Li.
- **`raw/`** — snapshots of third-party READMEs and articles, kept for citation and verification. They remain the property of their original authors under their own licences; the source URL is at the top of each file. They are **not** covered by this repo's licence. If you are an author and want a snapshot removed, please open an issue.
- **`.claude/skills/karpathy-llm-wiki/`** — vendored from [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki), MIT, © Yuhan Lei (see its own `LICENSE`).

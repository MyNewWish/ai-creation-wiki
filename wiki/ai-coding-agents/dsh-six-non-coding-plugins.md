# DeepSeek Harness beyond coding: six plugins (Windows control, Blender, decks, images, content ops, games)

> Sources: AI技能大师 (WeChat), "DSH的6种用法，看过都会用！！", 2026-12-19 (9-page image post; pages 1–3 and 9 read); GitHub metadata for name-matched repositories, collected 2026-12-27
> Raw: [2026-12-19-dsh-six-non-coding-plugins](../../raw/ai-coding-agents/2026-12-19-dsh-six-non-coding-plugins.md)
> Updated: 2026-12-29

## Overview

A WeChat series on **DeepSeek Harness (DSH)** plugins picks six that do something **other than writing code**. The selection bars:
- a commit within the last month;
- at least 800 stars;
- a real non-coding job;
- not recommended in the series' previous five issues.

The post notes that the Oh-My-DSH directory then listed 2,138 curated plugins. Stars show popularity, not fit for your work.

**Coverage note:** only pages 1–3 and 9 of the 9-page post could be read here. The pages detailing five of the plugins are hosted on a domain this environment blocks.

| Job | Plugin | Stars (post, Nov 25) | Repository (name match, collected 2026-12-27) |
|---|---|---|---|
| Operate Windows software (screenshots, clicks) | dsh-windows-mcp | 2,471 | helloHub1212/dsh-windows-mcp, MIT, 4332 stars |
| 3D modelling (place a table in Blender) | dsh-blender-plugin | 2,276 | sixtysevenlf/dsh-blender-plugin, BSD-3-Clause, 2629 stars |
| Design proposals (a 12-page deck) | deepseek-design | 2,071 | Devin-AXIS/deepseek-design, no licence detected, 2378 stars |
| Batch images (and re-run single ones) | [dsh-image-gen](../ai-video-creation/dsh-image-gen.md) | 1,744 | already in this wiki |
| Content operations (plan a week of topics) | dsh-media-desk | 1,720 | woniuniuniu/dsh-media-desk, MIT, 2014 stars |
| Game prototype | [DSH Game Studio](../ai-game-creation/dsh-game-studio.md) | 894 | already in this wiki |

## dsh-windows-mcp in detail

- **What it does.** It connects Windows-MCP to DSH through the desktop app's built-in MCP client. Its **18 tools** cover screenshots, click, type, scroll, the window list, the clipboard, processes, PowerShell and the file system.
- **Saves context.** It exposes **one entry point and expands tools on demand**, instead of loading all 18 definitions. Screenshots arrive as image attachments, so the model must be able to read images.
- **Safety defaults.** Computer Use is **off by default**. Authorisation lasts only for the current session and resets on restart. The post advises keeping it that way.
- **Gotchas:**
  - Windows only.
  - Clicks are scaled back from a 0.75 screenshot ratio.
  - It **locks if a human typed in the last 10 seconds**.
  - Setup needs the bridge enabled, authorisation granted and `uv` installed.
- **Best for:** repetitive clicking in the same software, or long tasks you don't want to babysit.

## Install advice

- **Don't install everything at once.** The post cites someone who installed 20 plugins in a day, after which DSH wouldn't start, so they had to reinstall.
- **Start with one plugin.** Pick the one that matches your most common job and run it for a week. Keep what you open daily, and uninstall what sits unused for a week. The author kept 3.
- **Plugins run code and can control your PC.** Install only from the real repository; see [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).

## See Also

- [Six video plugins for DeepSeek Harness](../ai-video-creation/deepseek-harness-video-plugins.md)
- [DSH Game Studio](../ai-game-creation/dsh-game-studio.md)
- [dsh-image-gen](../ai-video-creation/dsh-image-gen.md)
- [MCP for Blender](../ai-3d-and-motion/mcp-for-blender.md)
- [Open-source Skydive alternatives](skydive-open-source-alternatives.md)
- [Archify](../content-tools/archify.md): agent skill for interactive, editable HTML diagrams (10 types, Shift+E edit, repo diagnosis)
- [dsh-im](dsh-im.md): control DeepSeek Harness from WeChat, Feishu, DingTalk, Slack, Telegram and more; approvals and /steer in chat

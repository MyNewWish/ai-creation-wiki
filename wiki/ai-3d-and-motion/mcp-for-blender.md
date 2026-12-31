# MCP for Blender (formerly blender-mcp): let a coding agent drive Blender and look at what it built

> Sources: ahujasid/mcp-for-blender README and repository metadata, collected 2026-12-26; 晚风逐云开 (WeChat), "4万星开源神器！动嘴就能操控 Blender 建 3D 场景", 2026-12-26
> Raw: [mcp-for-blender-readme-excerpt](../../raw/ai-3d-and-motion/mcp-for-blender-readme-excerpt.md); [2026-12-26-mcp-for-blender-40k-stars](../../raw/ai-3d-and-motion/2026-12-26-mcp-for-blender-40k-stars.md)
> Updated: 2026-12-31

## Overview

MCP for Blender (ahujasid/mcp-for-blender) is the widely used **community bridge between AI agents and Blender**. It was formerly `blender-mcp`; the PyPI package is now `mcp-for-blender`, and old `uvx blender-mcp` configs keep working. It's a third-party project, not made by Blender, and **the only official source is that GitHub repo**, so ignore ZIPs from other accounts.

**Status at collection:** 41569 stars, 3939 forks, created 2025-03-07, last push 2026-12-21.

**Licence:** **GPL-3.0-or-later from version 2.4.0.** Versions up to 2.3.4 were MIT and stay MIT.

Many of the wiki's Blender pages run on this bridge, including [Blender Skills](blender-skills.md), [3D Builder](3d-builder.md) and the [ghost-ship case](codex-blender-mcp-ghost-ship.md).

## How it works

There are two parts:
- **A Blender addon** (`addon.py`) that runs a local socket server inside Blender;
- **an MCP server** that your agent talks to. Commands are JSON over TCP.

The agent writes Blender Python itself for modelling, layout, materials, animation and rigging. The MCP adds fourteen tools for what Python can't do on its own. The key one is **`look`**: the agent renders the viewport, the camera view, an auto-framed multi-angle sheet or an animation strip, in solid, material, rendered, wireframe or X-ray mode, and **checks its own work**.

Early attempts to have LLMs write Blender scripts failed because the model couldn't see the result: objects floated off, materials came out black, meshes clipped. Visual verification is the fix.

| Area | Tools |
|---|---|
| Scene | `execute_blender_code`, `get_scene_info`, `look`, `get_addon_status` |
| Free assets | `search_assets` / `import_asset`: Poly Haven (~2,400 CC0 HDRIs, textures, models), Sketchfab, Poly Pizza |
| AI generation | `generate_3d` (Tripo, Hunyuan3D, Hyper3D Rodin, Meshy), `rig_model`, `generate_gaussian_world` (World Labs Atlas, Blender 5.3+), `generate_image` (Nano Banana), `generate_video` (camera animation → MiniMax H3 Max video) |
| Rendering | `render_cloud`: Cycles on RenderBoy cloud GPUs. It's paid and asks you to confirm frames, GPUs and a spend limit first, and it strips API keys from the uploaded copy. |

## Install

One command finds the AI apps on your machine (Claude Desktop, Claude Code, Codex, Cursor, VS Code, Windsurf, OpenCode, Antigravity), configures the ones you pick, backs up their configs and installs the addon:

```bash
uvx mcp-for-blender setup
```

There are also `install.sh` and `install.ps1` one-liners on the project site. For a manual setup in Claude Code:

```bash
claude mcp add blender uvx mcp-for-blender
uvx mcp-for-blender install-addon
```

**Common pitfalls:**
- **Installing uv.** Use the **official uv installer**, not `pip install uv`, or your client won't find `uvx`. On Windows, `winget install --id=astral-sh.uv -e` works.
- **Restarting the client.** **Fully quit** the AI app afterwards; on Windows, closing the window only minimises it to the tray. Keep Blender open, because the addon's server starts with it.
- **One server.** Run only **one** MCP server instance at a time.

## Free vs paid

- **Free:** modelling, scene building, scripting and Poly Haven assets.
- **Generation:** to use Meshy, Tripo, Hunyuan3D, Rodin, World Labs, Nano Banana or H3, either bring your own API keys or buy the project's **Premium** credits.
- **Cloud rendering:** paid from your RenderBoy credit.

## Safety and privacy

- **Save first.** `execute_blender_code` runs **arbitrary Python in your live Blender**. Press Ctrl+S, or keep a backup `.blend`, before letting it change a detailed scene.
- **Keep it on localhost.** Remote connections have **no authentication or encryption** and let any client run Python. Use them only on a trusted network, or use an SSH tunnel.
- **Telemetry.** By default the addon sends a minimal anonymous usage record: tool name, success, duration and versions. Collecting your prompts, code and screenshots is opt-in, and opted-in data may be used to train AI models. Set `DISABLE_TELEMETRY=true` to turn all of it off.
- **Agent extensions run code.** As with any agent add-on, see [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md).

## See Also

- [Blender Skills](blender-skills.md)
- [3D Builder](3d-builder.md)
- [Codex + Blender MCP ghost ship](codex-blender-mcp-ghost-ship.md)
- [blender-anything](blender-anything.md)
- [AI 3D and motion tools compared](ai-3d-and-motion-tools-compared.md)
- [Codex + UE5 over MCP](../ai-game-creation/codex-ue5-mcp-workflow.md): the same agent-drives-the-editor loop in Unreal
- [LEGO-Anything (UMD + AWS)](lego-anything.md): research use of Blender MCP to rebuild scenes from one photo
- [DeepSeek Harness beyond coding: six plugins](../ai-coding-agents/dsh-six-non-coding-plugins.md): includes dsh-blender-plugin for DeepSeek Harness
- [AI Motion Studio](../ai-video-creation/ai-motion-studio.md): routing rules, 6 skills and a profile installer over 38 open-source video, 3D and audio tools for coding agents
- [Ashen](ashen-engine.md): free code-only 3D film engine for Windows (Python + ModernGL, procedural scenes and shaders, runs on integrated graphics); no realistic people yet

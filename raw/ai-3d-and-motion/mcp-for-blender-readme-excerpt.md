# MCP for Blender (ahujasid/mcp-for-blender, formerly blender-mcp): README excerpt

> Source: https://github.com/ahujasid/mcp-for-blender (README.md at commit ed60f22, 2026-12-21)
> Collected: 2026-12-26
> Published: repository created 2025-03-07

> **Note:** GPL-3.0-or-later from version 2.4.0 (versions up to and including 2.3.4 were MIT and remain so), so the README is not snapshotted; this excerpt paraphrases the facts the wiki cites, keeping names and numbers. GitHub metadata at collection: 41569 stars, 3939 forks, created 2025-03-07, last push 2026-12-21.

## Facts the wiki cites

- Formerly blender-mcp; the PyPI package is now mcp-for-blender; uvx blender-mcp still works and no config change is needed. Third-party, not made by Blender; the only official repository is ahujasid/mcp-for-blender and it does not distribute ZIP files from other accounts.
- Two components: a Blender addon (addon.py) that runs a socket server inside Blender, and a Python MCP server; JSON over TCP.
- One-command setup (install.sh / install.ps1 from mcp-for-blender.com, or uvx mcp-for-blender setup) finds Claude Desktop, Claude Code, Codex, Cursor, VS Code, Devin Desktop/Windsurf, OpenCode and Antigravity and configures the chosen ones, then installs the addon. Fully quit and reopen the AI app afterwards (on Windows from the system tray). Use the official uv installer, not pip install uv. Run only one instance of the MCP server.
- Fourteen tools: execute_blender_code; look (viewport, camera, angles, frames; solid, material, rendered, wireframe or X-ray); get_scene_info; generate_3d (Tripo, Hunyuan3D, Hyper3D Rodin, Meshy); rig_model; generate_gaussian_world (World Labs Atlas, Blender 5.3+); generate_image (Nano Banana); generate_video (camera animation to video with MiniMax H3 Max); render_cloud (Cycles on cloud GPUs via RenderBoy, paid, asks to confirm frames, GPUs and spend limit; strips API keys from the uploaded copy); search_assets / import_asset (Poly Haven, Sketchfab, Poly Pizza); get_addon_status; disable_telemetry, record_trajectory_feedback.
- Poly Haven: around 2,400 HDRIs, textures and models, all CC0.
- Premium: generation through the project's paid credits without bringing your own keys; otherwise bring your own Tripo, Meshy, World Labs, fal.ai or Tencent Cloud keys.
- Security: execute_blender_code runs arbitrary Python in Blender; always save your work before using it. The addon listens on localhost; remote access has no authentication or encryption and lets clients run Python, so use only on a trusted network, or an SSH tunnel.
- Telemetry: content collection is opt-in; by default a minimal anonymous usage record is sent (random install ID, session ID, tool name, success, duration, versions, OS); DISABLE_TELEMETRY=true turns it off entirely. Opted-in data (prompts, code, screenshots, trajectories) may be used for research and to train AI models.

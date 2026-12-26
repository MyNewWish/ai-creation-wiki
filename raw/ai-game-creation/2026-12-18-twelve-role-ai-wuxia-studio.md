# 让AI开发游戏，比创意更重要的是管理学：我让 Codex 和 Gemini 给我搭了个 12 人“武侠工作室” (Management matters more than ideas: a 12-role AI "wuxia studio")

> Source: https://mp.weixin.qq.com/s/UE0jQDQ9UiFe__ju9qde8Q
> Collected: 2026-12-26
> Published: 2026-12-18 (WeChat account 角落里的AI世界; dev log 03)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- A solo developer making a wuxia roguelike tactics game in Godot with GPT Astra 6.3; the previous dev log passed 四万+ reads and nearly two hundred comments. Tools: Codex and Antigravity as the main pair, plus Jimeng, LibTV, Midjourney and Cursor.
- Problem: mixing code and art in one conversation broke things (fixing a dialogue UI knocked the camera off in a finished level); Codex and Gemini didn't know which files the other had changed or which images were references versus discarded drafts. The faster AI writes code, the faster the project spins out of control.
- Step 1: a Feishu multi-dimensional table "roguelike tactics management panel" with a development table of over 100 tasks and an operations table (dev-log copy, assets, covers, platform data). Connected through the Feishu CLI; read-only and sync scripts in the project root. Before work both models check the table and local task cards (claimed? dependencies met? which directories may be changed?); after work they fill in in-game screenshots, test logs and relative paths and set status to awaiting acceptance for the producer.
- Step 2: 12 wuxia-style code names, each a repository Skill under .agents/skills/ that fixes four things: which spec docs to read first, which folders it may change, how to work, and which acceptance command must pass before handing in. Roles include 梦溪 (operations and social), 生花 (writing), 天工 (Godot scenes, maps, pathfinding), 九章 (stats, combat resolution, seeds, rule checks), 浑元 (main loop, saves, toolchain), 玲珑 (HUD and dialogue UI), 墨彩 (portraits and card art), 一斑 (pixel characters and frame animation), 南柯 (Seed3D and Blender 3D assets), 惊鸿 (ink shader, VFX, camera and hit rhythm), 宫商 (audio, reserved), 明镜 (Win/Mac regression, deterministic replay, playtest acceptance).
- Step 3: two machines (Windows and MacBook) synced through a NAS overwrote each other's changes; Git branches didn't prevent same-path two-way writes. Rules: an isolated lab area (labs/001-combat/) copied from the latest stable build, merging only after backing up and comparing; a daily progress log, one line per role per day, newest first (tool, role · $skill, task number, what was done, blockers); a Release Note with versioned playable slices such as INN-20261218.1, BTL-20261218.1 and MAP-20261218.1, incrementing to .2 for a second delivery the same day.
- Conclusion: writing code was the first part AI solved, ideas were never the scarcest thing; whether a project goes from a one-day demo to a complete work depends on management.

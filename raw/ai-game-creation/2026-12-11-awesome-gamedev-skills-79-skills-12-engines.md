# 想用 AI 做游戏的，这个 GitHub 项目一定要 (awesome-gamedev-agent-skills for AI game-making)

> Source: https://mp.weixin.qq.com/s/FZS-kv5fjnH16r9yt3zHvA
> Collected: 2026-12-27
> Published: 2026-12-11 (WeChat account 开源食谱; image post with caption)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption in English, keeping names and numbers. Images were not stored.

## Facts the wiki cites

- The pain in AI game-making is the engine work (scenes in Godot, saves in Unity, packaging in Unreal) and re-reading docs when switching engines.
- awesome-gamedev-agent-skills splits game development into 79 skills across 12 engines; say "add a double jump to my Godot character" and it recognises engine and task, picks only the movement and platformer skills, and skips the other 77.
- Install with one command: npx skills add gamedev-skills/awesome-gamedev-agent-skills; supports Claude Code, Cursor and others.
- Pitfalls: needs Node.js 22.20 or newer; don't install every skill at once, because agents have a text budget and too many skills make selection less accurate; Unity Editor, Unreal Editor, Roblox Studio and Godot C# .NET builds have not been run in the real editors, and the tests are model-graded, not tested by real people.

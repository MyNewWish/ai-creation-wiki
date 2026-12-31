# 一个人做游戏，先别急着买工具：20 个仓库全都免费，先装 3 个就能跑 (20 free repos for solo game dev; install three first)

> Source: https://mp.weixin.qq.com/s/nQGd7ZKPsM-0GNcs29U-Tw
> Collected: 2026-12-31
> Published: 2026-12-31 (WeChat account 踩蘑菇的大灰)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers and names. The author re-orders and comments on someone else's 20-repo list; the list's original creator is not named in the article. The closing promotion for the author's own game is omitted.

## Facts the wiki cites

- The author: more than 10 years of game back-end work, now making small games alone. The list has twenty open-source repos for solo game dev, all free; the list's creator installed three and took the other seventeen from official docs, and marked the list as AI-generated content.
- Engines (4): Godot (over 120k stars, 2D and 3D); Three.js (over 120k, 3D in the browser); Phaser (over 40k, 2D web games); Rapier (over 6k, collision and physics).
- Assets and sound (3): TRELLIS.2 (image to 3D model, VRAM-hungry, 24G minimum); pixelfx (244 code-generated pixel effects); ACE-Step 1.5 (local music).
- Auto play-testing and mods (2): Playwright (over 100k, runs the game, simulates keys, screenshots); Universal Modder (over 10k, PC game mods).
- AI scene control (4): MCP for Blender (over 40k; the list's creator tried it); Unity MCP (over 17k); Godot AI (over 4k); Unreal Engine Skills (over 2k, by Epic).
- Orchestration (7): Claude Code Game Studios (over 40k; 49 roles and 75 workflows); Awesome GameDev Agent Skills (over 18k; 79 skills across 12 engines); Godogen, OhMyGame, Three.js Game Skills, DSH Game Studio, Blender Skills. DSH Game Studio can export WeChat mini-games.
- The three actually installed: Phaser 4.3.0 by npm in ten seconds, 125 MB package, a coin-collecting demo (three coins in four seconds, ending 3 of 8); Three.js in two seconds, 22 MB, a spinning blue-purple knot with fourteen coloured balls; Rapier 12 MB package, 36 balls falling, 360 steps in 261 ms, stacking in four layers without tunnelling.
- Starter stacks: 2D = Phaser + Rapier + pixelfx; 3D = Three.js + Rapier + ACE-Step. Install three, finish one loop, then add more. Most licences are MIT or Apache; check terms before selling.
- The list's creator had only WorkBuddy and Doubao installed, not Claude Code; the orchestration layer needs a tool that supports Skills and MCP.
- The article author makes WeChat mini-games with Cocos (not on the list); tried pixelfx but its art style didn't fit their game. Advice: treat the list as a map, not a ready-to-work kit.

# AI开发游戏，真正的做法其实是这样的！ (This is how AI game development should really be done)

> Source: https://mp.weixin.qq.com/s/bdesBrbrBxDAVajB_LkgDw
> Collected: 2026-12-22
> Published: 2026-11-21 (WeChat account 小游码匠)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Its 24 screenshots were not transcribed. The article does not name the MCP extension's author or link a repository.

## Facts the wiki cites

- Subject: the right way to develop Cocos Creator games with AI. In the AI era the engine is called the last line of defence, because stage (scene) design is a core part and a game engine separates stage design from code.
- Many developers using AI to write Cocos Creator games skip the stage: AI does not build one, but hangs a script such as GameRoot on the Canvas root and generates the whole game dynamically, so the engine can no longer be used to intervene by hand. The game works but is rough compared with commercial, industry-standard work, and humans need to edit the stage, especially animation and art.
- The goal: make AI develop like a person, designing the stage, so the game can be heavily adjusted and optimised by hand.
- Step 01, CocosMcpServer: an MCP tool lets AI understand how to interact with the engine and send commands so the engine operates the stage like a person: creating nodes, adding Sprites, physics, materials and shaders, UI layout. You can watch the AI operate the panels like a human.
- Installing: the extension store has many MCP options; the author picked a free one, "Cocos-Mcp-Server", chosen from Extensions, then started from its panel.
- Step 02, Cursor drives the MCP: configure Cursor with an entry named "cocos-creator" pointing to url http://localhost:3000/mcp.
- Demo: a plane shooter (打飞机/飞机大战). The product document was dragged into the chat and animation, art, UI design, code, music and effects were all handed to Cursor, letting it choose models itself; Cursor generated sprite images, UI images and effects.
- Result: complete stage design and resource generation, with node creation, shaders and component attachment, so the developer can change e.g. the plane's style or shader properties.
- When the UI is not ideal, with a stage you can see and swap resources directly in the editor. Without a stage, AI-made games are hard to change and find things in; many draw dynamically with the Graphics component, which is harder still, leaving only more chat, drifting further from the project, burning more tokens and raising total cost.
- Conclusion: the MCP server gets an AI that really develops games to design the stage and write scripts, rather than an AI that just paints a canvas, and is easy for developers to modify. Tencent WorkBuddy and several domestic tools support configuring MCP.

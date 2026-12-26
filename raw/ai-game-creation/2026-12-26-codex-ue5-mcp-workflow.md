# 如何使用 Codex + UE5 自动开发游戏 (How to develop a game with Codex + UE5)

> Source: https://mp.weixin.qq.com/s/-ZUapxSir5DPkROTV70fHA
> Collected: 2026-12-26
> Published: 2026-12-26 (WeChat account 白泽软件开发; image post with caption)

> **Note:** The caption is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- Test that Codex really sees the editor: select a tree without naming it and ask which object is selected; then select the nearby rock and ask again. If both names match the editor, let it act.
- Step 1: in UE 5.9, enable the Unreal MCP plugin and the needed tool sets, start the local service and put its address in the project's .codex/config.toml; the default is http://127.0.0.1:8000/mcp. What Codex can do (read the scene, place objects, create Blueprints) depends on which tools are enabled.
- Step 2, fix the player's view first: for a portrait botanical-garden home screen, ask for a separate home level with a fixed camera, 9:16 framing, three coloured blocks marking a pond bottom-left, a big tree bottom-right and a central clearing; run the game and screenshot the player's view. Then adjust positions, clear the blocks, and add grass, shoreline and distant hills. Otherwise the AI may plant a forest and the camera ends up full of canopy.
- Step 3, have it verify its own work: the home screen has 192 widgets; Codex triggered button events in the running game switching normal, challenge, normal and read back the page index each time: 0, 1, 0; it scrolled the left and right menus and restored them. Combat isn't hooked up yet.
- Lesson: the thing most worth writing clearly is how you'll accept the result. For an automatic door: opens when the character approaches, closes when they leave; run twice, the second time standing in the doorway to see whether the door crushes the character.

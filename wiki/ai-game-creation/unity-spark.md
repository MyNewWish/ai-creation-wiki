# Unity Spark and Unity's internal AI game jam

> Sources: 游侠精灵 (WeChat), "没碰一行代码！Unity工程师用AI，10分钟做出手游核心玩法", 2026-12-17 (based on Unity's December 15 contest recap and Unity Play pages)
> Raw: [2026-12-17-unity-spark-internal-ai-game-jam-winners](../../raw/ai-game-creation/2026-12-17-unity-spark-internal-ai-game-jam-winners.md)
> Updated: 2026-12-21

## Overview

**Unity Spark** is Unity's tool for building games through conversation. On December 15 Unity announced five winners of an internal AI game-creation contest built with it. A WeChat article breaks down three of them.

Its availability is limited:
- Spark is still in a **region-limited closed beta** and is not open in mainland China.
- Projects **cannot yet be moved into the Unity Editor**.

Spark is Unity's own hosted chat-to-game route. Agents can also drive the full editor through Unity's CLI, Pipeline package and MCP mode (see [Sac's Little Prince workflow](sac-little-prince-ai-3d-game-workflow.md)).

## Three winning games

**Hyperwash** by Manuel, an Android platform engineer. You empty a dishwasher: tap same-type dishes into a stack and swipe them up to the cupboard, with a limited number of trips.
- **Effort.** Manuel says Spark had the core gameplay running in about 10 minutes, without him opening code or moving a scene object by hand. He then spent another 10 to 12 hours on it.
- **Bigger stacks pay more.** In the demo, three forks score +180 for one trip. Adding a fourth item (glasses stack with cups) lifts one trip to +320, taking the total from 590 to 910. Heavy pans are marked "2 HANDS", so only 2 fit per trip against 5 for ordinary dishes.
- **The rule teaches itself.** The score preview updates on every tap, so players learn the rule without reading it.
- **Built with Spark:** 3D objects partly from the Asset Store and partly AI-generated, Spark-made sound effects, and a leaderboard added with a single chat request. Spark polished the level transitions while he was at the gym. Unity did not publish his chat logs or per-feature timings.

**Brock & Hazel** by Andreas, a product designer on the graphics team, making his first game. A co-op puzzle with switchable characters: Brock the heavy badger pushes blocks, and Hazel the squirrel jumps, glides and pulls levers.
- **Workflow.** Andreas generated a style reference image with another AI tool to set the look. He wrote long prompts for whole levels (sky island, water world), queued them overnight and playtested level by level in the morning.
- **The spec point it exposes:** what the inactive character keeps doing after a switch. The badger has to stay on a pressure plate while you take the squirrel to the lever. A one-line prompt asking for the two characters to cooperate on opening the door (「两个角色合作开门」) easily misses that.

**Biscuit Hill** by Joe, a senior technical artist with 25 years' experience. A mouse sneaks through a Victorian mansion, hiding under furniture or ringing a servant bell to lure the cook away.
- **Roles.** Joe made himself creative director and **the AI technical director**, and says Spark offered ideas he hadn't thought of.
- **Two days of greybox first.** He spent them tuning jump height, reach, hiding spots and the human-to-mouse scale. A chair becomes a tunnel, and a thread spool becomes a landmark.
- **Mouse view.** Custom lens distortion and ACES grading. His own music, store props and some AI-generated models.

## Lessons the article draws

- **Fast core, slow polish.** About 10 minutes to a playable core, then 10 to 12 hours of iteration. Experienced devs spend their time on scale, pacing and rules, not code.
- **Write acceptance tests from the mechanic.** For Hyperwash, reset the same four cups and compare 2+2 against 4 at once on score and trips left. That test is the article's own suggestion; the video only shows the four-at-once case. For Brock & Hazel, test the badger leaving the plate early.
- **A/B the reward before scaling content.**
  - Version A: any matching set can be sent.
  - Version B: a live per-trip score preview is shown.
  - Watch whether players pause at the third cup to hunt for a fourth. If nobody does, fix the rule before building dozens of levels and art sets.
  - Without Spark (e.g. in China), placeholders, a score counter and one fixed layout in an existing engine project are enough.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Kidult Games' six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md), the human playtest gate in a hand-built harness
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md), the case for validating feel before content volume
- [Roblox Build](roblox-build.md), prompt-to-game for players at platform scale
- [TJ Codely in Unity: 《豆豆 Dusty》](tj-codely-dusty-unity.md): Unity 中国 agent; design doc to itch.io demo; four-part change briefs

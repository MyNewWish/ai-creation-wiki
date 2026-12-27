# A 20-minute AI prototype is not a five-year game: the SPGP clone row, and a three-prompt recipe for your own idea

> Sources: 黑猫AI炼金工坊 (WeChat), "AI做小游戏20分钟出原型，看清和5年成品的差距（附完整指令）", 2026-12-27; 露西AI笔记 (WeChat), "AI小游戏开发：游戏能玩，不代表真的好玩", 2026-12-27
> Raw: [2026-12-27-spgp-clone-20-minute-prototype-prompts](../../raw/ai-game-creation/2026-12-27-spgp-clone-20-minute-prototype-prompts.md); [2026-12-27-playable-is-not-fun-playtest-rules](../../raw/ai-game-creation/2026-12-27-playable-is-not-fun-playtest-rules.md)
> Updated: 2026-12-27

## The row

As the article tells it, an independent developer spent five years on the racing game **SPGP**. Someone then used ChatGPT for 20 minutes and US$11 to make a web imitation from its promo video, posted it on GitHub and mocked the original author. The author, worn down by rights enforcement and online abuse, said they'd leave game development after shipping 1.0.

| | SPGP (five years, solo) | AI copy (20 minutes, US$11) |
|---|---|---|
| Content | 48 tracks, 20 cars, 30 AI cars on track | One single page of about 4.5MB, 1 track |
| Experience | VR and steering-wheel support, 10 languages | Basic controls, barely running in a browser |
| Validation | Very Positive in Steam Early Access | Taken down by GitHub over suspected infringement |

The copy was quick only because the original author had **already spent years finding** the look, the camera rhythm and the core loop. Afterwards, many players bought the original on Steam. The article's takeaway is narrower and more useful: AI cut the cost of **checking whether your own idea is fun** from about half a year to 20 minutes.

## The recipe: three prompts, one HTML file

Use any coding agent (the article uses WorkBuddy) in an **empty folder**, so it can't touch your other files. The goal is **one `game.html` file that you double-click to play offline**. Don't ask for a whole racing game with a shop, skins, levels and leaderboards in one go; that opens to errors.

1. **Pin the design before any code.** Ask for one screen and **one core loop** (control, score, fail, restart), with no shop, login or story. Fix the keys, colours, scoring and the difficulty ramp, and require a single offline file with no external images or network calls. This works like a ten-line spec that cuts the features the AI likes to wander into.
2. **Generate the skeleton.** Draw everything with Canvas shapes or pixel blocks, and synthesise sound with browser audio. Include a start screen, a live score, collision and a one-click restart. **Zero errors first,** then ask how to test the feel. It counts as passing if it runs, collisions give feedback, and score and restart work.
3. **Tune with a minimal-change lock.** Change **one feel detail per request**, for example steering 20% less sensitive and a 150-millisecond screen shake on impact. State what must not change (scoring, start screen, restart), and ask for a list of the changed lines and why, so you can roll back.

## Limits the article admits

- **More than 3 stacked systems breaks things.** Once saves, talent trees and an economy interact, one change breaks three places, and you need someone who can split the code into modules.
- **Fun is in hand-tuned details.** AI writes a correct collision formula but not the right hit-stop or level pacing; that takes your own playtesting.
- **Don't clone.** Copying someone else's game, video or art gets taken down and draws a backlash. Use the recipe to test **your own** ideas.

## After the prototype: four playtest rules

A short post from 露西AI笔记 makes the point that **a game being playable doesn't mean it's fun**. Its four rules for testing a prototype with a few players who have never seen it:
1. **Don't explain.** Watch whether they work out the rules on their own.
2. **Don't intervene.** Record what they actually do and how they react.
3. **Find the sticking points.** Tell apart "can't understand", "too hard" and "just bored", because each needs a different fix.
4. **Change one thing at a time.** Adjust one key variable per round, then test again.

Validate the core mechanic first, and only then add levels, assets and outer systems. Fun is what players feel, not what the developer believes. This is the human check that agent self-tests can't do; compare the not-yet-played-by-a-person note in [Claude Code Game Studios](claude-code-game-studios.md).

## How this fits the rest of the wiki

- **Same lesson from other workflows.** The minimal-change lock is a small version of the scoped edits and rollbacks in [LEGO-Anything](../ai-3d-and-motion/lego-anything.md) and the [12-role AI wuxia studio](twelve-role-ai-wuxia-studio.md). The "one loop first" rule matches the [eight-stage AI game workflow](eight-stage-ai-game-workflow.md).
- **What a polished single-file game can be.** For a far more finished example, see [Kitewake GP: Iron Skies](../game-design-cases/kitewake-gp-iron-skies.md).
- **Prototype, then decide.** A prototype tells you whether the idea is fun. Whether it sells is a separate question; see [26 genres for solo AI game devs](../game-design-cases/ai-game-genre-matrix.md).

## See Also

- [Eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [12-role AI wuxia studio](twelve-role-ai-wuxia-studio.md)
- [Kitewake GP: Iron Skies](../game-design-cases/kitewake-gp-iron-skies.md)
- [26 genres for solo AI game devs](../game-design-cases/ai-game-genre-matrix.md)
- [Ten hit Chinese mini-game mechanics](../game-design-cases/ten-hit-mini-game-mechanics.md)
- [15 open-source projects for making a game alone](solo-game-dev-15-open-source-projects.md): the @MarkBaii list mapped to wiki pages, grey-box-first advice
- [Claude Code Game Studios](claude-code-game-studios.md): the template trades speed and cost for a design doc and acceptance evidence
- [PaperRoute](../game-design-cases/paperroute.md) and [Mercy Creek](mercy-creek.md): what the slower, polished end of AI game-making looks like

# Viral AI-made web games (late 2026)

> Sources: 轩窗拾瑾 (WeChat), "不会代码，AI造出百万访问游戏，你敢信？下面游戏你玩过几个", 2026-12-17
> Raw: [2026-12-17-six-viral-web-games-ai-made](../../raw/ai-game-creation/2026-12-17-six-viral-web-games-ai-made.md)
> Updated: 2026-12-22

## Overview

A WeChat roundup lists six browser games that went viral in late 2026. Each one opens from a link, with no install or signup. Five are described as made with AI models and the sixth was hand-coded. Together they show what a single prompt or a few hours of agent work can now ship, and that distribution through a link matters as much as the tools.

**Caution:** every number below is as reported by the article, which cites no sources. None has been checked here.

## The six games

| Game | Maker | Built with | Build effort | Reported traction |
|---|---|---|---|---|
| Aftershock | Matt Shumer | GPT-6.3 Astra, on Spawn | — | 150K players within three days of its December 12 launch |
| Saltline | Felix Rieseberg (Anthropic) | Fable 5.2, one-line prompt | Model ran 8 hours, about $550; output a single 1.4MB HTML file | Graphics mistaken for cloud gaming |
| Swingverse | Jake Fitzgerald | GPT-6.3 Astra | About 20 hours | Over 55K concurrent players in a day; 110K+ players in 24 hours |
| 八十亿分之一 (1 in 8 billion) | Jin Hwi-eus (Korea) | Claude | 4 hours | Peak 80K concurrent; about 58% played a life through to death |
| Streamer Brawl | (Spawn creator @hitbox) | AI-generated on Spawn | — | 2237 versions in two weeks |
| Baper Rasta | Omar Faruqe Riyad (Bangladesh) | Hand-coded JavaScript + Three.js | Two weeks | 5.3M monthly visits, average stay 8 min 17 s, 610K players, 5.46M sessions, no ad spend |

What each game is:
- **Aftershock** is pure destruction: rocket a city whose buildings deform, sink and collapse under detailed physics. It has no story and no goal.
- **Saltline** is a one-prompt FPS: a rainy-night dock mission (cut the relay, then extract). All 3D models, textures and 57 sound effects are generated in code at runtime. No asset files are downloaded.
- **Swingverse** is web-swinging between skyscrapers in a hand-drawn comic look. Players can adjust the lighting, music and style.
- **1 in 8 billion** is a life simulator. It places you in one of 172 countries according to real population shares, using UN, WHO and World Bank data, then asks you to make choices at life milestones.
- **Streamer Brawl** is a knock-them-off-the-stage fighter starring streamer characters.
- **Baper Rasta** is rickshaw chaos in Dhaka. The run ends with a shareable "newspaper" of the damage.

## Patterns

- **The browser is the platform.** All six are instant-play links. Two (Aftershock, Streamer Brawl) live on Spawn, a hosting platform for AI-made games.
- **Assets as code reach the high end.** Saltline generates its models, textures and sound in code, the same idea as the code-built 3D tools in this wiki, here applied to a whole game.
- **Iteration speed.** Streamer Brawl's 2237 versions in two weeks show how fast an AI-built game can be republished.
- **An idea still wins.** The hand-made Baper Rasta posts the largest numbers on the list. The article's own conclusion is that a quirky idea still matters as much as the tools.

## See Also

- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [Claude Code Game Studios](claude-code-game-studios.md), which also targets one-file browser games first
- [Open-source games list](../open-source-games/open-source-games-list.md)
- [img2threejs](../ai-3d-and-motion/img2threejs.md), assets as code for Three.js
- [Dirt Town](../game-design-cases/dirt-town.md), a hand-built solo hit carried by simulation depth
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md), why launch spikes fade
- [Roblox Build](roblox-build.md), the flood these hits stand out from
- [tibo.dog and pstack](tibo-dog-pstack.md), poteto's four-day agent-built survivors game
- [Where a solo AI-made game earns money](../game-design-cases/four-platforms-for-solo-ai-games.md), comparing four publishing routes
- [awesome-gpt-6.3-astra-games](awesome-gpt-6.3-astra-games.md), a 295-entry list of browser games made with GPT-6.3 Astra, plus their public prompts
- [Web game monetization platforms (11 routes)](../game-design-cases/web-game-monetization-platforms.md)
- [《沙威玛传奇》 Shawarma Legend](../game-design-cases/shawarma-legend.md): solo cooking game whose AI-cloned multilingual greeting went viral in China
- [小猫补光灯](../ai-industry/kitten-fill-light-app.md): no-code app, 小红书 posts as the launch engine
- [mini-browser-games](mini-browser-games.md): 106 vibe-coded single-file games with a Playwright audit and rating gates
- [Starglade](../game-design-cases/starglade.md): browser MOBA, a scope ceiling for web games
- [Why some AI-made Steam games sell](../game-design-cases/ai-made-steam-games-that-sell.md): three 76–83% positive cases and four rules

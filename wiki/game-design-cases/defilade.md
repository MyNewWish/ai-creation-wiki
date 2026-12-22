# Defilade (RBGames): a solo-developed RTS tops Steam

> Sources: 游戏陀螺 (WeChat), "一人做RTS登顶Steam畅销榜，我们正式进入了"对话即可做游戏"时代", 2026-12-16; 游戏葡萄 (WeChat), 全球畅销榜Top 1新游仅一人开发：他一边全球音乐巡演，一边做游戏？, 2026-12-19; 游漫天下事 (WeChat), RTS《掩蔽》两天登顶 Steam 榜，做它的就一个人, 2026-12-18
> Raw: [2026-12-16-defilade-solo-rts-tops-steam](../../raw/game-design-cases/2026-12-16-defilade-solo-rts-tops-steam.md); [2026-12-19-defilade-musician-solo-dev-behaviour-tree-soldiers](../../raw/game-design-cases/2026-12-19-defilade-musician-solo-dev-behaviour-tree-soldiers.md); [2026-12-18-defilade-sales-and-ai-acceptance](../../raw/game-design-cases/2026-12-18-defilade-sales-and-ai-acceptance.md)
> Updated: 2026-12-22

## Overview

*Defilade* is a modern-warfare base-building RTS made and published by one person, RBGames. It launched in Steam early access on 2026年12月15日 at 19美元 and was **1st on the Steam global top-sellers chart by revenue on launch day**. That is unusual for a genre the industry treats as too expensive even for big studios. The article credits a design trade-off rather than content volume. AI tools helped only with peripheral assets, and players are already questioning how much.

A second article (游戏葡萄) adds who made it and how. RBGames is Reinhardt, a touring musician who worked on the game backstage and in airport queues. He has nearly 30 years of RTS behind him: in 1996, aged seven or eight, he was making Red Alert maps, and he later scripted Delta Force 2 missions. The article guesses, from the site credit and the @Rbuhrgames YouTube account, that he is South African musician Reinhardt Buhr. That identification is the article's inference, not confirmed.

## Results

- **Launch:** peak concurrent players 16,195; over a thousand Steam reviews at 84% positive (Very Positive).
- **Sales (third article):** SteamDB estimated 六万份出头 (just over 60,000) copies in the first two days. At 19美元 that is over 百万美元 (one million dollars). This is an estimate, not a figure from the developer.
- **Reviews slipping:** reports on the 16th had it at 特别好评 (Very Positive) with 一千五百多条 reviews. By the 18th the positive rate was 78%, with over a fifth of reviews negative.
- **Wishlists:** the store page went live on 2026年9月21日. It gathered 100K (10万) wishlists in two weeks and over 200K (20万) before launch, all without ad spend.
- **Wishlist pace (second article):**
  - 2万 within a day and a half;
  - 7万 after a week;
  - over 20万 after a month or so.

  This disagrees with the first article's 10万 in two weeks. Both agree on 20万 before launch.
- **Reach:**
  - an early Reddit demo, built with simple cubes and free assets, drew about 6万 views;
  - a YouTube video on infantry cover is near 100万 views.
- **Pre-launch pace:** between the free demo in early December and launch, it shipped over 30 updates and more than 500 changes, per Steam's update logs.

## Why base-building RTS was "dead"

- **Cost against return.** A full RTS needs a campaign with cutscenes, pathfinding and AI for hundreds of units, and multiplayer balance. It also lacks the after-launch income of MOBAs or shooters. The article says investors routinely rejected the genre.
- **Even the tactics genre struggles.** Mimimi Games announced in August 2023 that *Shadow Gambit* would be its last game.
- **The heavy-content benchmark.** *Broken Arrow* (Steel Balalaika / Slitherine) took 2020 to 2025 to make. It has 300+ units, 10 specialisations and 19 campaign missions, at 49.99美元. It peaked at 38,753 players in its first week but now has Mixed reviews.

## The design bet

- **Keep the base building others cut.** Broken Arrow dropped base building and gathering in favour of pre-built armies and budget reinforcements. Defilade keeps the old-school core:
  - three factions, barracks, vehicle factories and forward bases
  - real supply trucks on the map
  - trenches, machine-gun nests, mines and anti-FPV-drone nets
- **Hand the micro to the soldiers.** Squads use nearly any cover, including vehicles and blown-down trees, and choose realistic tactics in auto mode. They drag, stretcher or rope-rescue their wounded. Single-player has a tactical pause and an after-action replay.
- **Marketing that sells itself.** Soldiers rescuing each other is visible in a short clip. One gameplay video explains the difference on YouTube and Reddit, so the visible standout feature brought the wishlists.

## How the soldiers work (second article)

- **Designed around survival instinct.** The developer's long-standing complaint was that RTS soldiers get a cover bonus just by standing near a wall. Even Company of Heroes fell short of what he wanted.
  - Each soldier has a name, a rank and a personality: some are aggressive and some patient, with different discipline and reaction speed.
  - Given an order, a soldier works out the way most likely to keep itself alive. It will use a wreck, or a tree a shell has just felled, as cover.
- **Emergent rescues.** Two medics carry a stretcher. If one dies, the other drags the wounded soldier alone. If the rescuer is hit too, others throw a rope from cover.
- **Interrogations.** Rebels take captured soldiers to tunnels for interrogation, and a dialogue box shows your base's intel leaking.
- **Traditional AI, not generative.** The soldier behaviour and the interrogation dialogue run on traditional behaviour-tree AI and pre-written scripts.
- **Physical detail:**
  - ragdoll physics on dragged wounded;
  - cover re-chosen as buildings take damage;
  - snow shaken off roofs by shelling, which then builds up again.
- **Failure mode.** A negative review describes an eight-man squad where one soldier went down. The other seven ran into enemy fire one by one to save him, until all were down.
- **Art changed by the cover system.** The developer chose Godot after trying Unity and Unreal Engine.
  - He wanted 2D buildings in the style of Red Alert and Sudden Strike 2. Soldiers can't see cover in a drawn house, though, so every building needed an invisible matching model.
  - He rebuilt the scene in 3D with orthographic projection to keep the classic look.
- **Self-published.** He turned down many publisher offers to start early access sooner and fund development from sales. He also composes and performs the game's music.

## Where AI fits, by the developer's disclosure

- **Hand-made:** all soldier and vehicle models; about 99% of animation is motion capture; most explosions and smoke come from an in-house particle tool.
- **AI-assisted:** some text, building assets, translation, and a few effects and animations. No real-time AI-generated content runs in the game.
- **Disputed by players.** The disclosure names no models and does not mention AI coding. Some Reddit players suspect "vibe coding" and say the UI text reads like Claude-style LLM writing. Others say they don't mind if the game fills a real gap.

- **Explosions tuned, not generated.** Per the developer's statement, most explosions and smoke are simulated by his own 3D particle software. AI was used only to tune them against footage of real explosions.
- **Industry voices shrugged.** Cliff Bleszinski (Gears of War) tweeted that he had predicted someone would make a great game with AI and players would suddenly stop caring, and that this might be the moment. Daniel Vávra (Mafia, Kingdom Come: Deliverance) asked whether anti-AI voices speak for players or a loud minority, and called the game excellent. The third article notes the comment sections were mostly calm. Its view is that whether a game is fun comes first and whether it used AI comes after. A small developer complaining that nobody played their "AI game" got the top reply 「别怪人家ai，你这游戏，我看了也不想玩」 (don't blame the AI; I wouldn't play your game either).

## Risks the article flags

- **Autonomy against readability.** When you zoom out to macro-manage, an idle soldier might be taking cover, preparing a rescue, or stuck in pathfinding. The more the AI decides for the player, the more it costs to tune command feedback, and once players feel their troops don't obey, novelty turns into frustration.
- **Solo scope creep.** Early access already holds five modes plus first-person sniping, drone control, online PvP and co-op. The plan is about 8 months of early access before a 1.0 campaign, all maintained by one person.

## Takeaways

The second article takes a stronger line: Defilade is unlikely to come from 许愿式开发 (wish-based development). Even with AI help on code, the developer had to know exactly what he wanted, for example handling which direction fire comes from and whether a damaged wall still gives cover. Its point is that for smart NPCs, 方向有时候比技术更重要 (direction sometimes matters more than technology). Behaviour trees can still feel new when they fit the gameplay. The developer himself expects marketing to become a developer's most important skill as sloppy AI-made games flood the market.


The article concludes this is neither an RTS revival nor proof that one person with AI replaces a big team. It does change the entry math for heavy genres. Two things together let a solo developer take a high-paying niche that big studios abandoned:
- a fun, easy-to-share system strength
- AI-lowered production costs for peripheral work

It ends on the "talk to make games" era (对话即可做游戏).

Compare [Dirt Town](dirt-town.md): another solo Steam hit from the same week. It also won on one deep, distinctive system rather than content volume, and also launched with a demo first.

## See Also

- [Dirt Town](dirt-town.md)
- [Retention design for AI-made casual games](retention-design-for-ai-made-games.md)
- [Viral AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [《卷尺人》 Tape Man](tape-man.md): another small-team Steam game grown from one mechanic
- [《沙威玛传奇》 Shawarma Legend](shawarma-legend.md): solo Jordanian dev; AI voice cloning for 14 languages
- [Dear Passengers (FLEXUS Games)](dear-passengers.md): 200万 wishlists and a video-first Android UA playbook
- [Starglade](starglade.md): a browser 5v5 MOBA with 200 Pilots, bots and online rooms
- [《沙堡 / Sandcastle》](sandcastle.md): another one-system Steam launch, wet-sand physics
- [Why some AI-made Steam games sell](ai-made-steam-games-that-sell.md): three 76–83% positive cases and four rules
- [The other half of an AI-game jackpot](ai-game-survivorship-and-distribution.md): survivorship, ad-driven distribution, and what made the Korean student's hit work

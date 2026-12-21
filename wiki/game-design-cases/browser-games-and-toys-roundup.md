# Browser games, toys and portals worth studying: two roundups

> Sources: 机器猫寻宝库 (WeChat), 我又找到一批很夯的在线游戏、网站合集, 2026-12-19; 纸鸢数码 (WeChat), 12 个爱不释手的免费游戏站，不用下载、不装模拟器，点开即玩, 2026-12-08
> Raw: [2026-12-19-online-games-and-sites-roundup](../../raw/game-design-cases/2026-12-19-online-games-and-sites-roundup.md); [2026-12-08-12-free-online-game-sites](../../raw/game-design-cases/2026-12-08-12-free-online-game-sites.md)
> Updated: 2026-12-21

## Overview

A WeChat roundup of free sites that play in the browser with no install. None is described as AI-made. They are useful as **reference designs**: small, polished browser experiences that show the bar for a one-page game or toy. The list also included Motrix, a download manager, which is off-topic here and was skipped.

## The sites

| Site | What it is | Why look at it |
|---|---|---|
| 街机厅 (games.linkdiary.cn) | 60 open-source web mini-games: shooter, match-3, brick breaker, gold miner, runner, memory | A retro arcade frame (coins, scores, player prompts) wraps many small games into one product |
| OGS (online-go.com) | Online Go with matchmaking, AI opponents, life-and-death puzzles, tutorials, ladders, tournaments, game review | A complete loop of learning, playing and reviewing around one classic game |
| PhET (phet.colorado.edu) | 一百七十多个 science and maths simulations with draggable parameters | Concepts as manipulable toys; compare the [electricity lab sandbox](../interactive-learning/electricity-lab-sandbox.md) |
| Planet (oskarstalberg.com) | A planet-building sandbox with mountains, forests, oceans, glaciers and villages; rotation, day-night, clouds | Tiny procedural toys with strong mood; the same author's City Generator and Brick Block |
| Paint Toys (paint.toys) | 20 constrained drawing toys: one-line drawing, text art, marbling, kaleidoscope, tessellation, zen sand, string art, pixel art | One constraint per toy makes good-looking output easy |
| 归线 (returnline.games) | 2D cave-diving: manage oxygen and lay a guideline to find the way back; chapters, events, daily maps | A single tense resource loop carries the whole game |
| Draw Sumo (x282665.com) | Draw your fighter's limbs, then redraw them mid-fight to push the opponent out | Drawing as input; the site hosts 上百款 short absurd physics and drawing games |

## Second roundup: portals, archives and single-page games

A second WeChat list (纸鸢数码) adds twelve no-download sites. The figures are the sites' own claims.

| Site | What it is | Why look at it |
|---|---|---|
| 谜页集 (miyeji.cn) | Chinese portal for ARGs and web interactive games, such as 《604 报修单》, 白房间 and 夏蝉博客; no login needed | The web as a puzzle medium; tags like "no obvious jump scares" help players choose |
| Y8 (zh.y8.com) | Portal since 2006: over 十万 games, 三千 HTML5/WebGL, 6 万 4 千 Flash games revived with Ruffle | Shows Flash archives surviving through an emulator |
| CrazyGames (crazygames.com) | 四千五百-plus instant-load games, such as Agar.io, Moto X3M and Smash Kart | A publishing target; see [web game monetization platforms](web-game-monetization-platforms.md) |
| Poki (poki.com/zh) | 1500 games, an Amsterdam team of 65, since 2014 | A publishing target too |
| Flash 保存计划 (flash.homes) | Archive of 237,825 original .swf files; no plugin, works offline | A reference library of classic web-game design |
| 电脑麻将 and 合成大西瓜 (tools.liumingye.cn) | Single-page HTML5 games: a mahjong table with discard practice, and the fruit-merge game with its red game-over line | Proof that one page can hold a full rule set or a viral loop |
| 经典 Joy, 小霸王, 海拥游戏大全, 在线 DOS 游戏, 老游戏在线玩 | Retro and emulator sites for FC, arcade, GBA, DOS (仙剑奇侠传, 大富翁 3) and more | Useful for studying old games, but see the caution below |

**Caution on emulator sites.** Several of these serve commercial ROMs and DOS games in the browser. The article doesn't discuss rights. Treat them as places to study design, not as a model for distributing your own or anyone else's games.

## Takeaways for AI-made web games

- **One clear constraint or loop beats feature piles.** This holds for Paint Toys' single rule per toy, 归线's oxygen and guideline, and Draw Sumo's redrawable limbs. It echoes the scope cuts in [TJ Codely's Dusty](../ai-game-creation/tj-codely-dusty-unity.md) and the demotion rules in [mini-browser-games](../ai-game-creation/mini-browser-games.md).
- **A collection needs a frame.** The arcade cabinet styling turns 60 unrelated games into one place to visit.

## See Also

- [mini-browser-games](../ai-game-creation/mini-browser-games.md)
- [Viral AI-made web games](../ai-game-creation/viral-ai-made-web-games-2026.md)
- [Electricity lab sandbox](../interactive-learning/electricity-lab-sandbox.md)
- [《沙堡 / Sandcastle》](sandcastle.md): a Steam no-fail sandbox in the Townscaper family
- [Web game monetization platforms](web-game-monetization-platforms.md)

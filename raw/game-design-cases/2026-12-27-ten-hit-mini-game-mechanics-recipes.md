# 10款爆款小游戏的底层机制，复刻配方全拆了 (The core mechanics of 10 hit mini-games, with remake recipes)

> Source: https://mp.weixin.qq.com/s/HRYsNS-obNvJQdPzF_nL4A
> Collected: 2026-12-27
> Published: 2026-12-27 (WeChat account Mahule的宝藏; author signs as 测不准余数; materials and prompts credited to 草帽小子)

> **Note:** The article is the author's copyright and is not reproduced, nor are its remake prompts or images. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers.

## Facts the wiki cites

- Pitch: for Douyin mini-game sites, don't force a new mechanic; the hits that worked in China come down to a few core mechanics, so reskin and retune. Each of 10 domestic hits gets a long image with mechanic breakdown, a colour card and a Chinese prompt to paste into AI.
- Common traits of all 10: portrait orientation, single-tap (or one-finger) controls, playable with one tap in a feed, and a results screen that makes a shareable score card.
- 羊了个羊 (layered match-3): tap uncovered tiles into a bottom tray of 7 slots, three of a kind clear, a full tray loses. Level 1 is a 3-second tutorial; level 2 uses hidden layers for "one step short" frustration but must be solvable. Regional leaderboards were its spread engine.
- 抓大鹅 (cluttered match-3): a 3D heap in a wok, tap surface items into a 7-slot tray, three clear; one shake-to-reshuffle button; level 1 passes in 15 seconds, level 2 adds item types and a countdown; result card shows time and province.
- 合成大西瓜 (physics merge): an 11-level fruit ladder from grape to whole watermelon; tap any x-position to drop; same fruits merge on contact; touching the top line for 3 seconds loses.
- 沉浸式清洁达人 (ASMR cleaning): Canvas two-layer mask for dirt, three tools (scrape, foam, pressure wash), tap-to-burst in the feed and swipe-to-wipe on the detail page, live cleanliness percentage, a before/after card at 100%. No win or lose.
- 打螺丝 (screw puzzle): tap uncovered screws into same-colour 3-hole boxes, otherwise into 5 holding holes; all 5 full loses; boards fall when unpinned. The holding-hole count is the difficulty knob, fixed at 5.
- 捞火锅啊 (hotpot frenzy): a nine-cell pot surfaces 6 ingredients with doneness rings; match the diner's order; combos add points, wrong or overcooked picks cost a heart; 60 seconds.
- 文字玩出花 (meme hunt): an SVG 1980s living room with 8 anachronistic objects to find, one free hint; players stuck on the last one screenshot to ask in comments, which is traffic in itself. Cost is in the art and jokes, not the code.
- 向僵尸开炮 (roguelike defence): an auto-aiming turret at the bottom; level-ups pause for a 3-choice upgrade card; the most stat-design-heavy of the ten.
- 咸鱼之王 (tap and loot): auto-attack plus tap for double fireball crits, chests per stage, three upgrade buttons (attack, attack speed, crit rate); the quirkier the hero the better.
- 跳一跳 (charge and jump): hold to charge, the piece squashes with a rising tone, consecutive centre landings score 2, 4, 6; blocks can carry brand shapes, the best fit for sponsored work.
- Difficulty guide: simplest mechanics are 合成大西瓜, 跳一跳 and the cleaning game (validate feel first); 羊了个羊, 抓大鹅 and 打螺丝 depend on level design, so don't change fixed values like slot and hole counts; 向僵尸开炮 and 咸鱼之王 depend on growth curves; 捞火锅啊 and 文字玩出花 depend on theme and memes.

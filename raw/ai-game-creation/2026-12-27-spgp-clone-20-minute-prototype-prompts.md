# AI做小游戏20分钟出原型，看清和5年成品的差距（附完整指令） (A 20-minute AI prototype versus a five-year finished game, with full prompts)

> Source: https://mp.weixin.qq.com/s/StbyPeavLC8dO6rTk2dX7g
> Collected: 2026-12-27
> Published: 2026-12-27 (WeChat account 黑猫AI炼金工坊)

> **Note:** The article is the author's copyright and is not reproduced; its three prompts are summarised, not copied. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. The SPGP story is as the article tells it; the wiki did not verify it independently.

## Facts the wiki cites

- An independent developer spent 5 年 making the racing game SPGP; someone used ChatGPT for 20 分钟 and 11 美元 to imitate it as a web version from its promo video, posted it on GitHub, and mocked the original author. The original author, worn down by enforcing their rights and online abuse, said they would leave game development after shipping the 1.0 release.
- The article's comparison: SPGP has 48 tracks, 20 cars and 30 AI cars on track, VR and steering-wheel support and 10 languages, and a Very Positive Steam Early Access rating; the AI copy was a single web page of about 4.5MB with 1 track, barely running basic controls in a browser, and was taken down by GitHub over suspected infringement. Afterwards many players bought the original on Steam.
- The copy only took 20 minutes because the original author had already spent years finding the retro low-poly style, camera rhythm and core gameplay. The real fact: AI cut the cost of validating whether an idea is fun from half a year to 20 minutes.
- Recipe with WorkBuddy in an empty folder, producing one HTML file you double-click to play. Wrong way: one sentence asking for a whole game with a shop, skins, levels and leaderboards, which opens to errors.
- Step 1: before any code, pin the game to one screen and one core loop (control, score, fail and restart), no shop, login or story; specify keys, colours, scoring and how difficulty rises; confirm a single offline HTML file with no external images or network.
- Step 2: generate one game.html; draw everything with Canvas shapes or pixel blocks and synthesise sound with browser audio so it works offline; include a start screen, live score, collision and a one-click restart; zero errors first, then say how to test the feel.
- Step 3, the minimal-change lock: change only one feel detail at a time (for example lower steering sensitivity by 20% and add 150 毫秒 of screen shake on impact); keep scoring, start screen and restart untouched; list which lines changed and why so you can roll back.
- Three limits: more than 3 stacked systems (saves, talent trees, economies) break easily and need someone who understands code structure; fun lives in hand-tuned details like hit-stop and level pacing; never copy other people's finished videos or art, only validate your own original ideas.

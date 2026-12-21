# 零代码，我们用 TJ Codely 在 Unity 里做出了《豆豆 Dusty》游戏

> Source: https://mp.weixin.qq.com/s/7cf-IEPI5Yl1AJ-DBFbv3Q (WeChat article by AIGC新知, 绛烨; game by 王袋鼠)
> Collected: 2026-12-21
> Published: 2026-11-27

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim, plus a few short quotes.

## Facts

- Game: 《豆豆 Dusty》, a music/exploration/light-puzzle adventure. 豆豆 is a meteor that fell into the sea and became a small black stone; 朵朵, a red starfish, builds launch pads to throw it. Notes the player touches form melodies that unlock abilities. Destination: 回响城, a city on a whale's back.
- Five 乐兽 (instrument creatures): 云鲸 Cloud Whale (strings/bass), 竖琴乐兽 Harp Creature (harp), 管乐兽 Windpipe Creature (pan pipe/organ), 龟鼓 Drum Turtle (drums, also bouncy), 铃鹿 Bell Deer (bells). The design doc also planned a StarRender timbre engine and future multiplayer co-performance.
- Tool: TJ Codely, the game-development agent from Unity 中国, supporting Unity and 团结引擎 (Tuanjie). Forms: TJ Cowork desktop app; VS Code / JetBrains plugins; CLI; a Bridge to the Unity or Tuanjie editor. Works across the whole project: scenes, scripts, asset relations; breaks down tasks, edits project files, runs tests, fixes from results. The authors used TJ Cowork with the model Kimi K3.1 Pro, giving it the design doc.
- First build: the agent suggested the prologue 潮池初见 (the stone waking on the beach) as the minimum playable slice — move/jump, interact, quest order, reach the exit. A play-order check (title → scene, shell → higher jump, exit → level end) produced 28 checks, all passed; the author did not write the test scripts.
- Bug 1: eyes stretched every few seconds. Prompt (plain language, no file named): the stone's and starfish's eyes stretch periodically, probably blink deformation, please fix. Cause found: blend-shape weights in the model use 0 to 1 while code used 0 to 100, amplifying the blink.
- Bug 2 / camera: mouse-look requested; the agent raised that a hidden cursor must reappear on Esc pause. Final: free mouse-look in game, cursor restored on pause.
- Scope cut: adding notes, creatures and quests made play confusing; author's line: 「不要一上来把所有元素堆到一起，我们是做游戏，不是做展厅。」 Route changed from find shell → collect stardust → jump onto reef → exit to meet 朵朵 → go to note island → listen to melody → touch notes in order (Do, Re, Mi, Sol) → unlock flight. Later reused: the 铃芽兽 — listen, press J to answer with the learned bell tone twice, press E to invite it along.
- Pitfall: the first rewrite left the old quest in the game. The author now tells the agent four things: what to add, what to keep, what old logic to delete, and which related features to recheck after the change.
- Game feel: a sea-riding sequence (starfish throws stone, lies down and grows, stone lands on its back) needed repeated manual playtests and before/after comparison; the author then described concrete changes (hold the turn a moment longer, slow the initial bounce). Rhythm, feel, art style and emotion still need the creator's own judgement.
- Shipping: the agent wrote play instructions from the implemented features (e.g. flight needs the melody learned first, then jump and hold Space). Windows single-player demo on itch.io: https://tizoworks.itch.io/dusty
- Seven-stage workflow: 1 clarify design; 2 pick the minimum playable version; 3 agent implements on the project; 4 automated checks along the player path; 5 human playtest and acceptance; 6 iterate with regression checks; 7 build, release, gather feedback. Key point: playtest after every small stage.
- Disclosure: the article ends by pointing readers to download TJ Cowork from the TJ Codely site; it reads as a showcase for the tool.

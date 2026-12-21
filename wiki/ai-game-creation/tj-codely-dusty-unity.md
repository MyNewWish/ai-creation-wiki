# TJ Codely in Unity: making 《豆豆 Dusty》 without code

> Sources: AIGC新知 (WeChat, 绛烨; game by 王袋鼠), 零代码，我们用 TJ Codely 在 Unity 里做出了《豆豆 Dusty》游戏, 2026-11-27
> Raw: [2026-11-27-tj-codely-unity-dusty-zero-code-game](../../raw/ai-game-creation/2026-11-27-tj-codely-unity-dusty-zero-code-game.md)
> Updated: 2026-12-21

## Overview

TJ Codely is a game-development agent from Unity 中国. It supports Unity and 团结引擎 (Tuanjie), and works on a whole project: scenes, scripts and how assets relate. It breaks a request into tasks, edits project files, runs tests and fixes what fails. It comes as:

- TJ Cowork, a desktop app (used here);
- VS Code and JetBrains plugins;
- a CLI;
- a Bridge into the Unity or Tuanjie editor.

The article follows a team that turned a written design document into a playable Windows demo with TJ Cowork and Kimi K3.1 Pro, without writing code. The demo is on itch.io (tizoworks.itch.io/dusty). The article ends by pointing readers to download TJ Cowork, so treat it as a tool showcase written by users, not an independent review.

## The game

《豆豆 Dusty》 is a music, exploration and light-puzzle adventure.

- 豆豆 is a meteor that fell into the sea and became a small black stone that cannot fly. 朵朵, a red starfish, builds launch pads to throw it where it can't reach.
- Notes in the world can be touched, and a melody of notes unlocks new abilities. The goal is 回响城, a city on a whale's back.
- Five 乐兽 (instrument creatures), each one part of a band:

  | Creature | Instrument | Role |
  |---|---|---|
  | 云鲸 Cloud Whale | strings, bass | low notes, harmony |
  | 竖琴乐兽 Harp Creature | harp | melody |
  | 管乐兽 Windpipe Creature | pan pipe, organ | wind |
  | 龟鼓 Drum Turtle | drums | rhythm; its shell is also a trampoline |
  | 铃鹿 Bell Deer | bells | high, bright notes |

- The design doc also planned a StarRender timbre engine and multiplayer co-performance, which were left for later.

## How the build went

1. **Minimum playable slice first.** Given the design doc, the agent proposed building only the prologue 潮池初见: the stone wakes on the beach and explores. The slice tested moving and jumping, interacting, quest order and reaching the exit.
2. **Automated play-path checks.** The agent checked the build in the order a player would act: start from the title, get a higher jump from the shell, end the level at the exit. It reported 28 checks, all passed. The author wrote none of the test scripts.
3. **Then a human playtest, which found what the checks missed.**
   - *Stretching eyes.* The prompt described only the symptom and named no script: the two characters' eyes stretch every few seconds, probably the blink deformation. The agent traced it to blend-shape weights. The model uses 0 to 1, while the code used 0 to 100, which blew up the blink.
   - *Camera.* For mouse-look, the agent raised a linked question on its own: if the cursor is hidden, should it come back when Esc opens the pause menu? Yes. One small change touched input, pause and UI.
4. **Cutting scope.** As notes, creatures and quests piled in, every feature worked but players couldn't tell what to do next. The author's line was 「我们是做游戏，不是做展厅」 (we're making a game, not an exhibition hall).
   - The old prologue route was find shell → collect stardust → jump onto reef → exit.
   - The new route is meet 朵朵 → go to note island → hear a melody → touch Do, Re, Mi, Sol in order → unlock flight. Music now drives growth.
   - The same pattern was reused later. With the 铃芽兽 you listen, press J to answer twice with the bell tone you learned, then press E to invite it along.
5. **Game feel by hand.** In one sequence the starfish throws the stone, lies flat and grows, and the stone lands on its back to ride. Getting it right took repeated runs on the same shore. The author compared before and after, then asked for concrete changes, such as holding the starfish's turn a little longer or slowing the stone's first bounce.
6. **Ship and write instructions.** The agent wrote play instructions from the features actually built. For example, flight is not just "press Space": you must learn the melody first, then jump and hold Space.

## Lessons the article draws

- **Brief changes in four parts.** The first prologue rewrite left the old quest running. The author now tells the agent:
  - what to add;
  - what to keep;
  - which old logic to delete;
  - which related features to recheck afterwards.
- **Passing tests is not the same as playing well.** The agent handles code, parameters and fixes. Rhythm, feel, art style and emotion still need the creator to play and judge.
- **Playtest after every small stage**, because coupling between features grows and late fixes cost more.
- **A seven-stage workflow:**
  1. clarify the design;
  2. pick the minimum playable version;
  3. have the agent build on the project;
  4. run automated checks along the player's path;
  5. playtest by hand and sign off;
  6. iterate with regression checks;
  7. build, release, and gather feedback.

## See Also

- [Unity Spark](unity-spark.md)
- [Kidult games: six-agent Unity workflow](kidult-games-six-agent-unity-workflow.md)
- [Eight-stage AI game workflow](eight-stage-ai-game-workflow.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)
- [mini-browser-games](mini-browser-games.md): audit pipeline for 106 vibe-coded games

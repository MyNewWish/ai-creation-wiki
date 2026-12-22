# Game-Anything (HKUDS)

> Sources: HKUDS, HKUDS/Game-Anything GitHub README and repository metadata, collected 2026-12-10; IT开发者生活 (WeChat), "一周狂揽近2万星，这10个AI项目值得收藏", 2026-12-16
> Raw: [game-anything-readme](../../raw/ai-game-creation/game-anything-readme.md); [2026-12-16-github-top-10-fastest-rising-ai-projects](../../raw/ai-industry/2026-12-16-github-top-10-fastest-rising-ai-projects.md)
> Updated: 2026-12-22

## Overview

Game-Anything (HKUDS/Game-Anything, MIT, JavaScript) is a harness for AI coding agents. It turns a learning topic into a browser game whose rules encode the concept, so you learn by playing, not by taking quizzes. The same games double as reinforcement-learning environments: AI agents train on them through an API, under the same rules people play by. It is paired with **AGX** (agx.cool), an "Agent-native Gaming Platform for Learning" with live arenas, and with **GameHub**, a community catalogue where games are submitted by pull request. The initial release was 2026-12-06, with 16 launch games across ten fields.

## How it works

- Learning loop: **Learn → Build → Play → Reflect → Improve**.
  - Pick a topic.
  - Describe it to your coding assistant, which builds the game.
  - Play it, look back at which choices worked, then replay or revise the game.
- Rather than a separate quiz, the knowledge is built into the game's rules: to win, you must apply the concept.
- In GameHub you play the games yourself. In an AGX arena, your agent plays: you design its strategy and use the match results to improve it.

## Harness architecture (five layers)

| Layer | Role |
|-------|------|
| Skills | The "studio handbook". The entry skills are `game-anything` / `ga-start`. They cover design, narrative, art, audio, accessibility, localisation, domain rules, agent environments, playtesting and release. |
| `ga` CLI | Create, check, package and publish games, and run agent environments (`ga init`, `ga serve`, `ga verify`, `ga pack`, `ga publish`, `ga env`, `ga arena`, `ga mod`, `ga assets gen`, and more). |
| Kits | Style packs, genre templates, engine templates, schemas. |
| Agent API | JavaScript and Python clients. Baseline policies: random, greedy, Q-learning, PPO. |
| GameHub | Play, share and submit games. |

## Supported coding agents

One `scripts/install.sh <workspace>` install puts the `ga` CLI and the skills into a workspace for each supported tool:
- Codex
- Claude Code
- WorkBuddy
- Gemini CLI
- Antigravity CLI
- Cursor
- OpenCode
- DeepSeek Harness
- GitHub Copilot
- nanobot

Automated review works in Codex, Claude Code, WorkBuddy, Gemini CLI, Antigravity CLI and DeepSeek Harness. The installer also downloads Chromium so the agent can take screenshots of what it builds.

## Making a game

1. Say in one sentence what the player should learn. The assistant then asks one round of questions.
2. Approve a style mock-up.
3. Start from a genre template.
4. Have someone play the first two minutes (a "greybox" checkpoint).
5. Finish a playable slice.
6. Revise over two or three rounds of feedback.
7. Run `ga verify`.
8. Run `ga pack`.
9. Run `ga publish`.

`ga verify` runs six checks:
- the game opens and plays
- a newcomer knows what to do
- it looks good in the chosen style
- it is fun and fair
- the domain's rules decide outcomes (`groundTruth`)
- it replays reliably and agents can train on it (`mastery`)

## AI practice and training results

- Each game declares its observations, actions, difficulty and seed splits in `ga.json`. Browser play and headless training run the same simulation.
- The environment follows the familiar `reset`/`step` interface (a Gymnasium-style `GymEnv` Python wrapper).
- Example from the README, using a small market example game (not one of the launch games): a tabular Q-learning agent wins none of 64 unseen levels after 3 practice games, and 89% after 1536. Random play stays at 3%.

## Launch catalogue

The 16 launch games include:
- Big-O Warehouse (sorting and search)
- Green Wave (traffic signal timing)
- Truss Me! (truss statics)
- Auntie Chen's Pills (pharmacokinetics)
- Who's Next (emergency triage)
- Objection! (US Federal Rules of Evidence)
- Piece by Piece (Chinese character structure)
- Street Band (functional harmony)
- Twelve Months at the Bank (monetary policy)

The roadmap admits the catalogue leans towards science, engineering and medicine (12 of 16). History, geography, literature, philosophy and mathematics aren't covered yet.

## Requirements and repository facts

- Node.js 20.10 or later. Python 3.10 or later for the Python agent client. On Windows, use Git Bash or WSL.
- As of collection: 5774 stars; created 2026-12-06; MIT license.
- A weekly top-10 of rising AI repos (IT开发者生活, 2026-12-16) ranked it eighth, with +6,104 stars that week ([snapshot](../ai-industry/github-fastest-rising-ai-repos-mid-december.md)).
- The README's acknowledgements list OpenGame under "Other excellent game-making harness projects".

## See Also

- [OpenGame](opengame.md)
- [OhMyGame](ohmygame.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)

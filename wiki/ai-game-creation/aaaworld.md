# AAAWorld: a human-rated benchmark for one-prompt game generation

> Sources: InfRec-Cardinal, AAAWorld GitHub README, collected 2026-12-21; Hyman的杂货铺 (WeChat), 一句话直出 3A 游戏还有多远？ Cardinal AI Lab&NUS开源 AAAWorld, 2026-12-04 (summarising the arXiv paper 2611.38800)
> Raw: [aaaworld-readme](../../raw/ai-game-creation/aaaworld-readme.md); [2026-12-04-aaaworld-how-far-from-aaa-games-single-prompt](../../raw/ai-game-creation/2026-12-04-aaaworld-how-far-from-aaa-games-single-prompt.md)
> Updated: 2026-12-21

## Overview

AAAWorld asks how close a coding agent gets to a commercial game from a single prompt. It comes from Cardinal AI Lab with NUS, HKUST and others.

Each of 1,001 tasks names a Steam game released 2016 至 2025 as a reference. The agent must build an original, playable Three.js scene, in 3D or 2.5D, that borrows only that game's core mechanics; code, characters, UI and assets must be original.

People then play the result and rate it against the reference. In total, 63 vetted raters gave 11,794 valid ratings across 979 playable builds.

Its headline finding: an automated checklist score and human-rated quality barely correlate, with a Spearman of 0.174.

The release includes:
- Apache-2.0 code for generation, Auto scoring and an arena;
- a 135-task open set (CC BY-NC 4.0 prompts);
- a trained reviewer model, the GRA LoRA on Qwen3.5-35B-A3B, on Hugging Face and ModelScope;
- a blind-play arena on bench.cardinal-agi.com.

## How it scores

- **RA (Reference Attainment).** The share of the reference game's quality reached, 0–100 in steps of 5. 0–49 means clearly worse than similar games; 50–74 means a recognisable loop with clear gaps; 75–100 means near the reference within the scene's scope. Raters watch the reference's intro and gameplay video first, then play.
- **EC (experience composite).** Raters grade stability, playability, visuals and interaction feedback from S to D (25 / 16.7 / 8.3 / 4.2 / 0), and the grades sum to 0–100.
- **Rating quality:**
  - the 63 raters were picked from over 1,000 volunteers by interview and trial;
  - ratings are blind to model, harness, round and strategy, and builds appear in random order;
  - a robust outlier model removed 342 submissions;
  - every build has at least 10 ratings, and inter-rater ICC is 0.727.
- **First impressions only.** The median rating session is 73 seconds, and each build gets about 20 minutes of play in total. The scores capture first impressions, not a full playthrough.
- **Auto.** A Playwright-driven agent (Codex + GPT-6 Astra) first checks six gates: the page loads, the runtime initialises, the canvas is visible and renders something, play can start, and there are no blocking errors. Any failed gate scores 0. Otherwise it scores 41 checks in 10 categories.
- **Tiers.** A first pass with Gemini 3.7 Flash split tasks into Easy, Medium and Hard. The open set holds 30 / 40 / 50 tasks from those tiers plus 15 challenge tasks; the other 866 stay closed and rotate.
- **EEE (Efficient Elimination Evaluation).** Elimination saves rating budget: 8 models play Easy, the top 4 go to Medium, and the top 2 go to Hard.

## Results

### Single prompt (OpenCode harness)

| Model | Easy RA | Medium RA | Hard RA |
|---|---|---|---|
| GPT-6 Astra | 46.61 | 48.21 | 42.71 |
| Opus 5.5 | 40.94 | 38.99 | 40.37 |

- **Easy and Medium:** Astra's leads are significant.
- **Hard:** the gap is not significant.
- **Auto disagrees:** on Easy, Auto ranked Opus 5.5 higher (86.75 vs 81.95).
- **Challenge set:** Opus 5.5 beat Astra by 4.86 under OpenCode, winning 11 of 15 tasks. Later additions scored Fable 5.2 48.07, GPT-6.2 Astra 45.01 and Gemini 4 Neon 38.18.
- **Elo ladder (11 generators):** Fable 5.2 1,789, GPT-6.2 Astra 1,692, GPT-6 Astra 1,685, Opus 5.5 1,657. Fable 5.2 was rated only on the 15 challenge tasks, so its rank is not directly comparable.
- **The harness matters about as much as the model:**
  - across five harnesses, Opus 5.5's RA ranged 40.52–46.71 and Astra's 31.95–41.85;
  - both did best under OpenCode;
  - one prompt with Astra gave RA 48.0 under Codex but 23.6 under Prime, though both passed all six gates.

### Four rounds of revision (15 challenge tasks, Astra, Codex and OpenCode)

| Feedback strategy | Mean RA gain, round 4 − round 1 | Weak dimensions repaired (R1 below B → R4 above B) |
|---|---|---|
| HITL-Player (player scores and comments) | +5.06 | 29/32 (90.6%) |
| HITL-Dev (senior developers' critiques) | +3.21 | 26/32 (81.3%) |
| Fixed prompts | −0.25 | 24/32 (75.0%) |
| Obj-RSI (feed back the Auto score and check report) | −3.35 | 7/32 (21.9%) |

- **Optimising the checklist backfires.** With Obj-RSI, Auto rose (+3.49 and +4.45 on the two harnesses) while human RA fell (−3.72 and −2.97). The paper reads this as proxy optimisation, since the 41 checks don't measure what players feel. In one Persona 5 Royal-style battle, the Obj-RSI branch scored Auto 95.0 but RA 31.3. The player-feedback branch scored Auto 90.8 and RA 45.4, because enemy weaknesses and damage became readable.
- **Not just repeat raters.** The player-feedback lead holds (3.67 and 5.01) after excluding raters who gave feedback on the same task.
- **Different shapes over rounds.** HITL-Dev peaked at round 3 but had the fewest regressions. Obj-RSI had the most.

### What drives the human score

- **Playability dominates.** On 977 builds the per-dimension coefficients were playability 1.74, visuals 1.14, interaction feedback 0.74 and stability 0.66.
- **Weak spots.** 28 of the 30 shared first builds were weakest in visuals or playability.
- **Good looks don't make up for weak play.** Builds with good visuals and weak play scored below their task's mean, while the reverse scored above it.
- **The checklist fails at the top.** Auto averaged 84.84 against a human RA of 39.86.
  - Above Auto 80, the correlation with RA drops to 0.025.
  - Above Auto 95 it is −0.351, but that subset is small and its interval crosses zero.
- **AAA references.** Within the same model and tier, tasks referencing AAA games got 3.31 lower human scores. Auto showed no such gap.

### A trained reviewer (GRA)

- **Training.** GRA was trained on 205 tasks to predict bias-adjusted human scores from 16 replay frames.
- **Absolute error.** GRA-35B's mean absolute error is 6.92 (validation) and 7.45 (test), against about 25 for frozen GPT-6 Astra and about 30 for frozen Qwen3.5-35B-A3B. A 9B GRPO-trained version that plays the game itself reaches 7.58 and 7.85.
- **Ranking.** Ranking ability barely improved: test Spearman was 0.383 against 0.381 for frozen Astra. So GRA suits coarse screening, not fine ranking.

## Takeaways for AI game makers

- **Checks prove a game runs, not that it plays well.** Passing gates and checklists proves a build runs, not that it's fun. Optimising an automated score can make games worse.
- **Players beat checklists as feedback.** Short player feedback (overall score, four grades and a comment) was the only strategy that steadily raised quality.
- **Fix playability first.** The core loop moves human scores more than polish does.
- **Test your harness.** Codex, OpenCode and other harnesses can matter as much as the model choice.

## Caveats

- **Scope.** It rates controlled Three.js scenes, not full games or engine pipelines, and on first impressions of about a minute.
- **Small samples:**
  - multi-round results cover 15 tasks, one model and two harnesses;
  - GRA was validated and tested on only 25 tasks each;
  - the article notes the paper doesn't explain the 977 vs 979 build gap or report collinearity checks.
- **Unverified here.** Facts come from the README and one WeChat summary of the paper; I did not read the paper itself.

## See Also

- [awesome-gpt-6.3-astra-games](awesome-gpt-6.3-astra-games.md): a list of Astra-made browser games
- [Eight-stage AI game workflow](eight-stage-ai-game-workflow.md): an essay arguing against generating the whole game at once
- [Retention design for AI-made casual games](../game-design-cases/retention-design-for-ai-made-games.md)
- [Three.js Game Skills](threejs-game-skills.md)
- [OpenGame](opengame.md)
- [AI game creation tools compared](ai-game-creation-tools-compared.md)

# shuohao-skills (eternityspring): AI short-drama skills with script-checked quality gates

> Sources: eternityspring, shuohao-skills GitHub README, collected 2026-12-20; 起源创业笔记 (WeChat), AI短剧别再让模型自由发挥：这个7600star的开源项目给每个环节都加了脚本质量门, 2026-12-20
> Raw: [shuohao-skills-readme](../../raw/ai-video-creation/shuohao-skills-readme.md); [2026-12-20-shuohao-skills-script-quality-gates](../../raw/ai-video-creation/2026-12-20-shuohao-skills-script-quality-gates.md)
> Updated: 2026-12-20

## Overview

shuohao-skills is an Apache-2.0 set of seven agent skills that turn a novel into shoot-ready material for AI short dramas (短剧) and motion comics. It produces:
- an adaptation outline;
- character, scene and prop bibles;
- a screenplay;
- opening staging;
- storyboards packed for MiniMax H3 or Seedance.

It is agent-agnostic: any agent that can read `SKILL.md` and run the bundled Node.js scripts can use it. Claude Code and Codex are the supported examples.

The WeChat article counted 7600 stars and 1000 forks, 127 days after the repo was created. It was already the most-starred full-pipeline entry in [Awesome Short Drama Skills](awesome-short-drama-skills.md).

Its central idea is in the article's line 写提示词是"劝模型"，写质量门是"管模型" (writing prompts *persuades* the model; writing quality gates *governs* it). Each stage's requirements are code that runs on the output, not a checklist the model is asked to follow.

## The seven skills

| Skill | Produces | Gates (assertions, per the article's run) |
|---|---|---|
| novel-outline | adaptation notes, cast, payoff-beat (爽点) table, per-episode synopses, asset list; `checkup` mode diagnoses an existing outline without changing it | 14 (249) |
| novel-characters | character profiles, design and voice prompts, model sheets; prompts only, no images | full validator (337) |
| character-refs | real reference images for any character: a front full-body anchor first, every other view generated from it | 6 image gates (233) |
| novel-art | scene and prop bibles: consistency anchors, lighting and state variants, scale references, white plates with no people or hands | 10 (151) |
| novel-script | scenes as beat flows, duration estimated from reading speed, per-character line book with voice prompts for TTS | 10 (154) |
| novel-staging | opening positions per scene from scene images: a draggable top-view report and blocking sentences | 8 (99) |
| novel-storyboard | segments (≤15 s per generation) → cuts (2–5 s) → keyframes; exports MiniMax H3 / Seedance production packs | 18, one optional (336) |

In total there are 60 + 6 gates and 1559 self-test assertions. The article notes that novel-characters' SKILL.md says 329 assertions where the run gave 337: the docs lag the code, which suggests the tests really run.

## What the gates check (examples)

- **Outline (14 gates):**
  - casting limits: 1–5 leads, ≤ 10 important supporting roles, ≤ 10 functional roles;
  - main scenes capped by episode count (60 集 → 10), and ≤ 8 narrative props;
  - pacing: no gap over 3 episodes between payoff beats, a hook in episode 1, the big payoff not pushed to the last episode;
  - every character, scene and prop registered must actually be used;
  - synopses are narrative, with no quoted dialogue.
- **Script:**
  - episode length within ±15% of target, with dialogue at 4.5 字/秒 and action at 2.5 秒 per beat;
  - lines ≤ 35 字;
  - speakers must be in the scene or marked VO;
  - the hook paid off within the first 3 beats;
  - at least one action beat per scene.
- **Art:**
  - 3–5 anchors per item;
  - no people or hands in plates;
  - English-only prompts with no character names.
- **Storyboard:**
  - every cut 2–5 s, and at most 3 people in frame without a breakdown;
  - H3 alignment and cut times audited verbatim, and claimed dialogue copied verbatim;
  - prompt language checked in both directions;
  - no character names in video prompts;
  - no times, shot numbers or image references in Seedance shot text, because the model would draw them.
- **Reference images:** size, aspect ratio, ≤ 20 MB, PNG and background whiteness. The README is explicit that the gates cannot judge likeness, angle or framing.

Two design choices make the gates credible:
- **Every gate has a breaking test.** The self-tests feed bad input, such as six leads, nine props, or a prop pointing at a missing beat, and assert that the gate blocks it.
- **A failed gate does not stop rendering.** The HTML report shows a diagnosis banner pointing at the episode or line, so you fix the cause rather than regenerate everything.

## Opening staging

The article singles out novel-staging as a step most AI-drama pipelines skip. A script implies who stands where, and an unconstrained video model fills that in differently every shot. The skill works in four steps:
1. Find 4–20 objects (tables, chairs, doors) in each scene image.
2. Map them onto a top-down plan.
3. Place each character by the script: anchor object, side, sitting or standing, facing.
4. Generate opening blocking sentences in code.

The HTML report lets you drag people around the plan and export the edits. Without scene images, positions are inferred from the art bible and marked as a draft.

Two limits: the storyboard does not import `staging.json` automatically, so the agent has to copy the blocking sentences across. The skill also makes no images or video.

## Running it

- **Install:** `git clone` the repo, then run `./scripts/install.sh`. It symlinks the skills for Claude Code and Codex, so `git pull` updates them in place.
- **Requirements:**
  - Node ≥ 18, standard library only, no npm dependencies;
  - your agent session's own model quota, with no API key.
- **Images:** only character-refs needs an image model. It can use your own ComfyUI (Qwen Image), codex image generation, an OpenAI key (GPT Image 2), or a custom command.
- **Self-tests:** `for f in skills/*/scripts/selftest.mjs; do node "$f"; done` runs every self-test in about a second, without calling a model.
- **Outputs:** each stage writes JSON (for machines), Markdown (for people) and an interactive HTML report. `scripts/report.mjs` merges five of the reports into one page; staging and character-refs are not included yet.
- **Sample:** the bundled 《渡口》 adapts a short story into 6 episodes × 2 minutes, with 4 characters, 3 scenes and 4 payoff beats, passing every gate.

## Caveats

- **Chinese-first.** novel-characters writes Chinese profiles even from an English novel, and its validator rejects English in those fields. Reports can render in English with `--lang en`.
- **Limited verification.** It has been tested only on macOS with Node 24 and has no CI. The author argues the one-second local self-tests make CI unnecessary. The article recommends running the self-tests first on Linux.
- **Not one-click.** A finished episode needs six stages chained together, plus the manual staging handoff.
- **Commercial ties.** The author also sells Reelbench Studio, a paid offline AI-video workspace built on local Codex and self-hosted ComfyUI, and runs a paid AI-video group. The README carries sponsor ads for H3 and image APIs. The author calls these separate services from the free skills.
- **Open issues at the article's writing:** the staging skill was missing from the release package, and a request for ref2va-format prompts was still open.

## See Also

- [Awesome Short Drama Skills](awesome-short-drama-skills.md): the curated list where this is the top full-pipeline entry
- [Short-Drama Factory](short-drama-factory.md): a script-only short-drama skill
- [OpenTV / OpenDesign TV](opentv.md): a canvas workbench your agent drives over MCP
- [MiniMax H3](minimax-h3.md): the video model the storyboard packs target
- [cinecode](cinecode.md): a skill with its own guard hooks and measured checks, rendering films in code instead
- [AI video creation tools compared](ai-video-creation-tools-compared.md)

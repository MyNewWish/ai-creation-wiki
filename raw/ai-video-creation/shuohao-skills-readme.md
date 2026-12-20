# shuohao-skills (eternityspring/shuohao-skills) — README excerpt

> Source: https://github.com/eternityspring/shuohao-skills (README.md at commit d40251d278d60b0e88c812685fb005e835334125, committed 2026-12-16)
> Collected: 2026-12-20
> Published: Unknown

> **Note:** Apache-2.0 licensed. Excerpted rather than snapshotted whole because the README carries the author's personal contact details and sponsor advertising; this file keeps the facts the wiki cites, paraphrased, with names, numbers and commands verbatim. Star count not collected.

## Facts

- Tagline: "Agent-agnostic skills for AI short-drama production" — from a novel to shoot-ready material: character bibles, adaptation outlines, scene & prop bibles, screenplays, opening staging, storyboards. Works with any Agent that can read `SKILL.md` and run the bundled scripts; Claude Code and Codex are supported examples.
- Seven skills: six production stages plus standalone character reference generation. Pipeline: source novel → novel-outline → novel-characters / novel-art / novel-script (iterate with each other) → novel-staging → novel-storyboard → video production packs; character-refs supplies reference images to the storyboard.
- novel-outline: five-piece outline (adaptation notes, cast, beats, per-episode synopses, asset list incl. narrative props); all 14 quality gates script-checked; checkup mode for existing outlines.
- novel-characters: character bible — profiles, design prompts, voice prompts, model sheets; seeded from outline.json.
- character-refs: actually generates reference images for characters from any story; a front full-body anchor first, every other view generated from it.
- novel-art: scene and prop bibles — consistency anchors, lighting and state variants, scale references, no-people/no-hands white plates; all 10 quality gates script-checked.
- novel-script: scenes + beat flow; per-episode duration deterministically estimated from reading speed; gated cold-open hook in the first 3 beats; per-character line book with voice prompts for TTS.
- novel-staging: opening positions from screenplay and scene images (seat or standing position, facing, presence, extras); staging.json, an editable draggable top-view HTML report, and opening blocking sentences; all 8 quality gates script-checked. The storyboard does not automatically import `staging.json` yet — the blocking sentences are handed over by the agent. It generates no images or video.
- novel-storyboard: segments (one generation, ≤15s) → cuts (2–5s hard gate) → keyframes (master pinned at 0.00s, sub-frames at their cut marks), with MiniMax H3 prompt alignment and cut times audited verbatim.
- Reports default to a Chinese UI; `render --lang en` for English. character-refs ships Chinese, English and Japanese UIs.
- `scripts/report.mjs` assembles five stage reports (outline, characters, art, screenplay, storyboard) into one page; it does not include the staging report or the character-refs gallery. The five reports share 57 class names, 13 with different meanings, so selectors are scoped; `report-selftest.mjs` has 92 assertions.
- Install: `git clone` then `./scripts/install.sh`, which detects Claude Code and Codex and symlinks each skill (so `git pull` takes effect immediately).
- Requirements: Node ≥ 18, standard library only, no npm dependencies; model quota from your current session, no API key needed; image model only for character-refs — your own ComfyUI (Qwen Image), local codex image generation (ChatGPT plan quota), an OpenAI API key (GPT Image 2), or a custom command.
- Chinese-first: novel-characters produces Chinese profiles even for an English novel, and its validator rejects English in those fields.
- Conventions: every skill needs `SKILL.md` and a `scripts/selftest.mjs` that calls no model and costs no quota. No CI; self-tests run in about a second. Only tested on macOS with Node 24; Linux and older Node unverified.
- Sponsor/promotion section: APIMart, 秘塔科技 (MiniMax H3 API), 优云智算; Reelbench Studio, a paid AI video workspace by the same author delivered as offline-running source code (local Codex + self-hosted ComfyUI); 赛博班底, a WeChat mini program of reference images by the author. The author also states they are open to work.

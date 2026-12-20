# AI短剧别再让模型自由发挥：这个7600star的开源项目给每个环节都加了脚本质量门

> Source: https://mp.weixin.qq.com/s/apG_HRpZnz5s6tRkl8-NhA (WeChat article by 起源创业笔记)
> Collected: 2026-12-20
> Published: 2026-12-20

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim, plus short quotes.

## Facts

- shuohao-skills: 7600 star, 1000 fork, Apache-2.0, open for 127 天; main language JavaScript; repo 15.6 MB; 8 位 contributors (the main one with 96 次 commits); NOTICE file for third-party notices.
- Problem framed: longer prompts, more examples and finer character cards only persuade a probabilistic model; this project writes quality requirements as code.
- Gate counts and self-test assertions as the writer ran them: novel-outline 14 道 / 249; novel-art 10 道 / 151; novel-script 10 道 / 154; novel-staging 8 道 / 99; novel-storyboard 18 道 / 336; novel-characters a full validator / 337; character-refs 6 道 image gates / 233. Total 60 + 6 道, 1559 项 assertions. novel-characters' SKILL.md says 329 but the run gave 337. Root report assembler self-test: 92 项.
- character-refs image gates: size 300–5760, aspect ratio 0.4–2.5, ratio matches, ≤20MB, white enough background, plus a PNG check in code. The gates cannot check looks, angle or framing — you must look at the images yourself.
- novel-outline's 14 gates: protagonist group 1–5; important supporting ≤ 10; functional roles ≤ 10; main scenes capped dynamically by episode count (60 集 → 10); narrative props ≤ 8; one-off scenes have a workaround; no gap over 3 集 between payoff beats (爽点); episode 1 has a hook; the big payoff is not pushed to the last episode; each episode has three columns with hook/cliffhanger required; three-in-frame shots have a breakdown plan; generation difficulties go on a warning list; complete references (no unused characters, idle scenes or zero-episode props); synopses are narrative, no quoted dialogue.
- Every gate has a breaking test case in the self-test proving it blocks (e.g. 6 protagonists, 11 functional roles, 9 props, a prop pointing at a non-existent beat).
- Failed gates do not stop rendering; the report shows a diagnosis banner pointing to the episode/line. Checkup mode: `node novel-outline.mjs checkup <outline.json>` prints ✓/✗ without changing anything.
- novel-script gates include: episode duration within ±15% of target (dialogue at 4.5 字/秒, action at 2.5 秒/拍); single line ≤ 35 字; speaker must be in the scene or marked VO; hook paid off within the first 3 beats; at least one action beat per scene.
- novel-art gates: 3–5 anchors, at least one lighting state, no people or hands, prompts all in English, no character names in prompts; props add state variants, a scale phrase in the prompt, hands in the negative prompt, pure-white sheet backgrounds.
- novel-storyboard's 18 gates (one optional): every cut 2–5 秒; no more than 3 people in frame without a breakdown; H3 alignment instructions derived from the storyboard and audited verbatim, cut times checked; claimed dialogue verbatim in <d> blocks; prompt language matches promptLang in both directions; no character names in video prompts (allowed in keyframe prompts); Seedance shot text must not contain times, shot numbers, image references or protocol symbols, because the model draws them.
- novel-staging: reads scene images to find 4–20 objects, maps them to a top-down plan, places characters by the script, then a program writes opening blocking sentences; draggable top-view report; 8 gates; 99 assertions, including rebuilding the algorithm embedded in the HTML page to check it matches the CLI. Without scene images, positions are inferred from the art bible and marked draft.
- Install via git clone + `./scripts/install.sh` (symlinks for Claude Code and Codex). Run all self-tests: `for f in skills/*/scripts/selftest.mjs; do node "$f"; done` — about one second.
- Output layout: per-stage folders (outline, characters, art, script, staging, storyboard with manifest.json and one folder per segment of prompt.md + frames). Each stage gives JSON, Markdown and an interactive HTML report; HTML and PNG are regenerable and can be gitignored.
- Weaknesses listed: only verified on macOS + Node 24; no CI; a full run needs six stages chained and manual staging handoff; the author also sells Reelbench Studio and a paid AI-video group ("two independent services"); sponsors APIMart and 秘塔科技; 2 open issues (12 月 4 日: staging skill missing from the release package; 11 月 12 日: ref2va prompt support), both with 0 comments; image generation needs your own setup.
- Bundled sample 《渡口》: a short story adapted to 6 集 × 2 分钟, 4 characters, 3 scenes, 4 payoff beats, all gates passing.

## Short quotes

- 质量门不是给你读的清单
- 写提示词是"劝模型"，写质量门是"管模型"。

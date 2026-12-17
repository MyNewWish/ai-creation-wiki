# 49个游戏代理人帮你开发各种小游戏

> Source: https://mp.weixin.qq.com/s/Y5XeKorflUByZ1CORONDEA (WeChat article by 一人AI作坊)
> Collected: 2026-12-16
> Published: 2026-12-15

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English (names, commands and numbers verbatim), plus a few short quotes. Read the original at the source link above.

## Subject

- A Chinese walkthrough of Claude Code Game Studios (https://github.com/Donchitos/Claude-Code-Game-Studios), described as a project with 四万三千星 (about 43 thousand stars). MIT, free.
- Counts as stated: 49 个代理人, 75 个能喊的命令, 15 个自动检查, 14 条代码规矩, 62 份文档模板.
- Directors are said to request Opus; most other agents inherit the current model, so many agents does not mean extra spend.

## `/prototype` and growing a game

- Example prompt: `/prototype 做一个钓鱼游戏，稀有的鱼只在黄昏咬钩`. Four steps: questions with defaults (say 「你定」), one-page brief keeping your words, a browser game that opens with a double-click (graphics drawn, no emoji placeholders; saying 「中等力度」 saves cost), headless-browser key-press checks. Handover card ends saying no one has played it yet.
- A vague idea such as 「赛车游戏」 first gets two or three one-line pitches to choose from.
- Growing: `/next-step`, `/create-stories` → `/dev-story` → `/story-done`. At around nine story cards (九张卡左右) it offers to switch to studio mode.
- `/setup-engine godot 4.7` locks version and writes reference docs; four targets: Web (default), Godot 4, Unity, Unreal Engine 5.
- Release: `/release-checklist`, `/launch-checklist`, `/write-changelog`, `/patch-notes`, `/hotfix`, `/day-one-patch`.

## Rigor comparison (from the README)

- minimal (default): 1 doc before code, 0 分钟; standard: 30 docs, 58 分钟. Both produced running, tested games; two blind reviewers plus one human playtest ranked standard last. The extra 29 documents bought traceability, not fun.
- `system_overrides` raises one system's rigor. Visible changes need the game run, observed and a screenshot kept in `production/qa/evidence`, even in minimal.

## Agent roster as grouped by the article (49)

- 主管层 4: creative-director, technical-director, producer, art-director.
- 部门头 7: lead-programmer, qa-lead, narrative-director, audio-director, game-designer, systems-designer, level-designer.
- 专员层 15: gameplay-programmer, ai-programmer, technical-artist, sound-designer, engine-programmer, tools-programmer, network-programmer, security-engineer, accessibility-specialist, ux-designer, ui-programmer, performance-analyst, prototyper, writer, world-builder.
- 引擎专员 15: five Godot (godot-specialist, gdscript, csharp, shader, gdextension), five Unity (unity-specialist, ui, shader, dots, addressables), five Unreal (unreal-specialist, ue-blueprint, ue-gas, ue-umg, ue-replication).
- 运营和支持 8: devops-engineer, release-manager, live-ops-designer, community-manager, analytics-engineer, economy-designer, localization-lead, qa-tester.

## Command catalog (75), per `studio-tests/catalog.yaml` categories

- 把关与评审 4 (gate-check gives PASS, CONCERNS or FAIL; design-review; review-all-gdds; architecture-review)
- 开工把关 2 (story-readiness, story-done)
- 搭骨架 7 (create-epics, create-stories, dev-story, create-control-manifest, propagate-design-change, map-systems, vertical-slice)
- 写文档 7 (architecture-decision, design-system, quick-design, ux-design, ux-review, art-bible, create-architecture)
- 查问题 12 (consistency-check, code-review, balance-check, asset-audit, content-audit, tech-debt, scope-check, estimate, perf-profile, security-audit, test-evidence-review, test-flakiness)
- 冲刺管理 6 (sprint-plan, sprint-status, milestone-review, retrospective, write-changelog, patch-notes)
- 团队编排 9 (team-ui, team-combat, team-narrative, team-audio, team-level, team-polish, team-release, team-live-ops, team-qa)
- 日常杂活 28 (incl. start, next-step, brainstorm, setup-engine, prototype, cut, adopt, localize, smoke-check, soak-test, asset-spec, day-one-patch, project-settings, skill-test, skill-improve)

## Generation APIs (the article's Q&A)

- No image/video API is needed for the core work (code, design, tests, release).
- `asset-spec` does not make images; it writes prompt text per asset (shape language, palette, composition, exclusions) for Midjourney / Stable Diffusion-style tools. The project says calling image APIs is future work.
- Design for future keys: a skill needing an API key would read it from an environment variable, never the project config, which only records which generator is used. No image-API code exists yet.
- Audio: `team-audio` designs mixing (buses, volume sliders, ducking music under dialogue); it does not generate sound. No text-to-video or image-to-video anywhere in the 49 agents / 75 commands.

## Limits

- Agents ask first with two to four options and write only after you approve; full automation needs separate settings.
- The engine route and single-system design-doc deepening are marked by the project as not yet tested with the full comparison (「还没做过上面那种完整对照测试」).

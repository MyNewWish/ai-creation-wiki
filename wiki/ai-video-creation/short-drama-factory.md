# Short-Drama Factory

> Sources: lixiaoxiao9888-create, short-drama-factory GitHub README and repository metadata, collected 2026-12-10
> Raw: [short-drama-factory-readme](../../raw/ai-video-creation/short-drama-factory-readme.md)
> Updated: 2026-12-26

## Overview

Short-Drama Factory v6.0 (lixiaoxiao9888-create/short-drama-factory, Python, MIT) is **not a video generator**. It is an agent **skill** (`SKILL.md` entry point) for industrial-scale **script writing** of vertical short dramas for Douyin / Hongguo (红果) and overseas markets. The README says explicitly that it only produces the script layer and does not touch storyboards, assets or video. As of collection: 790 stars; created 2026-08-09.

## What it contains

- **Format tiers:**

  | Tier | Episode length | Episode counts |
  |---|---|---|
  | Standard (default) | 90～120 秒 | 30～60 (recommended), 60, 80 or 100 |
  | Long | 150～195 秒 | 30, 40 or 50 |
  | 漫剧 (comic drama) | 60～90 秒 | 60, 80 or 100 |

- **Genres.** 50 genre tracks graded on a domestic-vs-overseas dual track. Traditional high-conversion tropes, such as 霸总 (domineering CEO) stories, are kept for overseas release only.
- **Interaction modes.** Ten slash-command modes, e.g. `/写剧本 第N集`, `/剧本医生`, `/合规审核`, `/终检`.
- **Automated checks** in `scripts/`, including the six-script self-check `run_all_checks.py`:
  - `validate_episode.py`: machine checks E1~E27, filmability gates E37~E40, and compliance gates E41~E43
  - `rolling_checkpoint.py`: rolling state for long series
  - `final_qc.py`: final check with `PASS(0)` / `BLOCKED(1)` / `INCOMPLETE(3)` exit codes
  - `export_script_json.py`: structured JSON for downstream storyboard tools
- **Regulation.** v6.0 aligns with the 2026-12-01 Chinese broadcast regulator (国家广播电视总局) micro-drama governance measures. Compliance gate E42 blocks content involving minors and school bullying.

## Role in a pipeline

It can feed a downstream storyboard/video tool such as [ArcReel](arcreel.md), [DramaClaw](dramaclaw.md) or [Toonflow](toonflow-app.md) via its JSON export.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [shuohao-skills](shuohao-skills.md): novel-to-storyboard skills with script-checked quality gates
- [Agnes Video Generator](agnes-video-generator.md): one sentence → 1–30 shot story with narration and subtitles, on free cloud models

# PRINTFILM

> Sources: yi1108, printfilm GitHub README and repository metadata, collected 2026-12-10
> Raw: [printfilm-readme](../../raw/ai-video-creation/printfilm-readme.md)
> Updated: 2026-12-10

## Overview

PRINTFILM (yi1108/printfilm, MIT, Python) is an "AI short-video marketing and AI short-drama creation platform". Its README is in Chinese, and it is at version 0.2.0. As of collection: 7077 stars; created 2026-09-10.

## Two modes

- **AI 漫剧 (comic drama).** One sentence becomes an outline, summary and script. An asset library holds characters, scenes and props, and the script is parsed into shots for storyboard editing and a canvas.
- **AI short video.** Runs in steps:
  1. settings
  2. copy and storyboard
  3. reference image to image
  4. image to video
  5. composite preview

  It defaults to 9:16, about 60 seconds, in a 3D-animation style. Four non-photoreal styles are offered.

## Stack

- **Backend:** Python 3.12, FastAPI, SQLAlchemy, PostgreSQL and Redis.
- **Admin:** users, orders, templates, tasks and model routing. Models are set through a TokenFree key in the admin backend.
- **Deployment:** Docker.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Huobao Drama](huobao-drama.md)

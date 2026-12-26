# Agnes Video Generator: MIT self-hosted short-video pipeline on free Agnes AI models, with no GPU or subscription

> Sources: 小众学习 (WeChat), "不买订阅、不要显卡：这个 MIT 开源视频工具，一个免费 Key 就能出 720P 短片", 2026-12-26; lcy362/agnes-video-generator repository metadata, collected 2026-12-26
> Raw: [2026-12-26-agnes-video-generator-free-key-720p](../../raw/ai-video-creation/2026-12-26-agnes-video-generator-free-key-720p.md)
> Updated: 2026-12-26

## Overview

**Agnes Video Generator** (lcy362/agnes-video-generator, **MIT**, 1434 stars at collection) is an independent, self-hosted app built on the **free models and free API key from the Agnes AI platform**. The models run in Agnes's cloud, so there's **no GPU** and no subscription. The pipeline is open source; the models are not.

With the default agnes-video-2.5-flash model it makes **4–12 second 720P clips** from text or images, and turns one sentence into a **multi-shot story with narration and subtitles**. You can also use it as a hosted web version or as an agent skill (agnes-video-generator-skills).

## Six tasks, one model chain

All six task types share one free model chain: agnes-3.0-flash writes the text, agnes-image-2.5-flash makes images, agnes-video-2.5-flash makes video, and **Edge TTS** does voices (193 voices, no extra key).

| Task | What it does |
|---|---|
| Single-shot clip | Text or image to video, first/last frame, reference images (default: 5 s, 16:9, 720P) |
| Multi-shot story | One sentence → 1–30 shots: story, script, per-shot video, narration, subtitles, stitch |
| Long-form script video | Splits long text into 5–12 s segments at about 4 characters per second |
| Digital-human talking head | Its own splitting and narration rules |
| Poetry video | Its own splitting and narration rules |
| Simple image | One image call, for covers or character sheets |

## The multi-shot pipeline

- **12 tracked stages,** from story and script to character references, end frames, video, audio and subtitles, then stitching.
- **Continuity mode.** Choose `keyframes` (the default: first and last frame per scene, interpolated), `ti2vid` (the last frame of one scene seeds the next) or `none`. This decides whether the shots read as one story.
- **Subtitles and voice are separate tracks.** Subtitles come from word-level timestamps as SRT, and are laid over the whole stitched video rather than shot by shot, which avoids drift.
- **Built for failure and queues:**
  - State is saved after every stage, so a stopped task **resumes without re-calling APIs**.
  - Token-bucket rate limits, with multiple keys rotated on 429.
  - A **long-task mode** for when the free shared queue is full (HTTP 503).
  - A **manual mode** that stops at each checkpoint so you can swap in output from other tools.
- **Simple stack.** FastAPI plus Vue 3, moviepy with bundled ffmpeg, and no database: one folder per task.

## Hands-on

The reviewer ran the bundled **mock regression suite** with no key, on Windows 11 with Python 3.13.14.
- **What passed:** the single-shot test passed, and a 3-shot story produced a 15-second vertical MP4 with mixed audio and burned-in subtitles. Of the full suite, 29 of 30 cases passed; the one failure was a Windows file-lock race.
- **Fixes needed:** two dependency tweaks (Pillow pinned down, tqdm upgraded).
- **What this does and doesn't show:** it proves the orchestration works. It says nothing about image quality, because the mocks return test-pattern video.
- **Real use:** the reviewer says free generation works but is **slow and takes repeated tries**.

## Cautions

- **Free means a shared queue.** When it's full, jobs wait, up to 60 minutes in long-task mode.
- **Avoid 9:16 on the 2.5 models.** It has a known upstream problem with the picture coming out lying on its side; 16:9 and 3:4 are steadier.
- **MIT covers only the code.** Check the Agnes model terms for commercial use, and the separate paid tier (Infistar) if you enable it.
- **No login.** It listens on localhost by default. Don't expose it to the internet.
- **Keys are tied to a site.** International and China keys are separate.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [FreeVideo](freevideo.md)
- [Short-Drama Factory](short-drama-factory.md)
- [OpenTV (OpenDesign TV)](opentv.md)

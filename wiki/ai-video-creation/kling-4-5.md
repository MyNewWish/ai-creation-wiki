# Kling 4.5 Preview (可灵 4.5)

> Sources: Kling AI press release (via Asia News Network), 2026-12-15; Kent Dhani (Higgsfield blog), 2026-12-16; AI奔雷手 (WeChat Channels), 2026-12-17; Higgsfield Studio (Higgsfield blog), 2026-12-23
> Raw: [2026-12-15-kling-45-preview-launch-press-release](../../raw/ai-video-creation/2026-12-15-kling-45-preview-launch-press-release.md); [2026-12-16-kling-45-manga-fight-workflow-and-prompts](../../raw/ai-video-creation/2026-12-16-kling-45-manga-fight-workflow-and-prompts.md); [2026-12-17-kling-45-manga-boy-breaks-into-3d-clip](../../raw/ai-video-creation/2026-12-17-kling-45-manga-boy-breaks-into-3d-clip.md); [2026-12-23-kling-45-for-anime-3-scenes-breakdown](../../raw/ai-video-creation/2026-12-23-kling-45-for-anime-3-scenes-breakdown.md)
> Updated: 2027-01-02

## Overview

Kling 4.5 Preview is a hosted, paid video model from Kling AI, launched 2026-12-15 as an early look at Kling 4.5. It generates up to 45 seconds in one go, with dialogue, music and sound effects, and has a cheap 480p draft mode. The guides collected here pitch it for stylized and hand-drawn animation. Every source here is either the vendor, a platform that resells the model, or a repost, so treat the quality claims as unverified.

## What it does

| | |
|---|---|
| Input | text-to-video, image-to-video; exact start frame, or up to 10 reference images in Higgsfield's form |
| Length | 3 to 45 seconds per generation |
| Resolution | 480p draft, 1080p final |
| Aspect ratios | 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, or automatic |
| Audio | dialogue with lip sync in over 18 languages, music, sound effects |
| Access | Kling website, MCP, API; also resold on Higgsfield |
| Precision Mode | API option that keeps an enterprise user's own script or storyboard in control |

**Cost on Higgsfield** (checked 16 Dec 2026): a 25-second take is 25 credits as a 480p draft and 62.5 credits at 1080p, so a final costs 2.5 times its draft (62.5 / 25). The press release gives no prices.

## Workflow

1. **Design first.** Make character sheets and empty locations before any video, or a single start frame. A start frame sets the character, place and style of the whole shot.
2. **Combine references.** Higgsfield Studio fitted 15 images into five collages grouped by subject; each collage counts as one reference.
3. **Have an agent write the prompt.** Both guides connect Claude to Higgsfield, give it the story in plain words and get back a timed shot list.
4. **Draft at 480p.** Change one beat at a time, then render the same shot at 1080p.
5. **Clean up.** Check fast shots frame by frame and redraw broken frames against the character sheet.

## Prompt formula

In order: the story in one sentence, timed beats, the look, the rules, what to avoid.

- Set length and aspect ratio in the settings. Writing them in the prompt does nothing, according to Kent Dhani.
- With a start frame, describe only what moves, and describe newcomers once, in full.
- Use one main action per beat, and say how the beat ends.
- For montages, fix who stands left and right. In a match cut, keep the face at the same spot and size.
- Give each effect its own physics, so viewers can tell whose attack is whose.
- When asking for wild animation, say where it stops: smears only from speed or impact, calm faces keep their shape.

## Example: breaking out of the page

A WeChat Channels post by AI奔雷手 shows a 45-second Kling 4.5 animation by an unnamed overseas creator. A manga boy punches through the paper, climbs from 2D into the 3D world, then folds a paper plane and flies away. The caption quotes the creator: "AI没有取代我的想象力，它让想象力自由了" (AI didn't replace my imagination, it set it free). It gives no prompt or workflow, and only the caption was read, not the video.

Kent Dhani's fight documents a related trick, a style change inside one continuous shot:

- **Make the switch its own beat.** At 12–14s the picture splits into three comic panels and the hero bursts through the middle one.
- **Give the look per time range.** Colour anime until 12s, black-and-white ink from 14s.
- **Say what survives.** Only the hero's cyan fire and the giant's purple eyes and attacks keep their colour.

The same structure may suit a 2D-to-3D break, but no source here tests that.

## Limits

- **Fast motion still breaks.** In the lava chase, "in the fastest moves, the guy's face and body lose their shape".
- **Showcase clips are edited.** That chase was prompted for 45 seconds, but the finished clip runs about 82 seconds. Kent Dhani ran his take a few times and kept a favourite.
- **Sound is a first version.** Higgsfield Studio would still hire a sound designer, composer and voice actors for a final film.

## See Also

- [MiniMax H3 (video model)](minimax-h3.md): open-weight alternative you can run locally
- [Vidu S3](vidu-s3.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [SeaArt (海艺互娱)](seaart.md): resells an earlier version, Kling 4.0
- [cinecode](cinecode.md): animation written as code, with no video model

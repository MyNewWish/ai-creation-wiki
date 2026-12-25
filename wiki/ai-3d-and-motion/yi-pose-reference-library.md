# YI Pose Reference (YI动作参考): 4385 faceless pose images plus copyable pose descriptions for AI image generation

> Sources: 阿东叨叨 (WeChat), "免费动作库自取，4385张随便用，这次做了升级！", 2026-12-24
> Raw: [2026-12-24-yi-pose-reference-library-4385](../../raw/ai-3d-and-motion/2026-12-24-yi-pose-reference-library-4385.md)
> Updated: 2026-12-25

## Overview

A creator's free **pose reference library** for controlling character poses in AI image generation, storyboards and figure-drawing practice. It's one local web page with two libraries and **4385 images** in total. Everything is a faceless mannequin with no watermark, and the images are stored locally, so it filters and searches offline.

**Access:** the post gives no public link. You follow the WeChat account and send the keyword 动作 by private message. It's a lead-generation download, and licence terms beyond "free to use" aren't stated.

## The two libraries

| | Pose placement library (new) | Pose database (original) |
|---|---|---|
| Poses | 491 actions in 15 categories | 288 poses in 4 series |
| Views | front, 3/4 side, side | front, top-down, low-angle, side, oblique |
| Styles | 3D mannequin and line art | grey faceless line art |
| Images | 2946 | 1439 |
| Extra | **copyable plain-text pose description** for every action | arrow keys step through angles and poses |

- **Categories in the new library:** standing, stylised, fashion, chair and floor sitting, kneeling and squatting, lying, half body, two-person interaction and cooperation, sports and action, dance, hero / cinematic, indoor daily and daily.
- **Series in the old library:** full-body shaping, standard, upper body, and two-person.

## The useful idea: image plus words

The upgrade adds a **pose placement description** to every action. It spells out facing, centre of gravity, hips, knees, toes and torso lean, for example P066, an S-curve standing pose. You paste the description **together with** the reference image into an image-editing model.

The author tested four poses this way with grok-imagine-image-2.0, producing 4:5 portrait photos at about 2K:
- P066, S-curve standing;
- P045, looking back over the shoulder;
- P068, classic pin-up sitting;
- P474, fists on hips looking up.

Arms, legs and body orientation matched the references in all four. Scene, clothing and the person came from the prompt.

## Tips

- **Reuse the same pose** across generations for consistent results, such as a character sheet or a comic sequence.
- **The mannequins are faceless,** so add face, clothing and background through the prompt or other reference images.
- **Same idea in 3D:** for game or 3D characters, the same idea of fixing a pose reference first appears in [the Little Prince AI 3D workflow](../ai-game-creation/sac-little-prince-ai-3d-game-workflow.md), which starts from a four-view T-pose. To pose a 3D figure yourself, see [Humanoit](humanoit.md).

## See Also

- [Humanoit](humanoit.md)
- [Mesh Avatar Studio](mesh-avatar-studio.md)
- [The Little Prince AI 3D game workflow](../ai-game-creation/sac-little-prince-ai-3d-game-workflow.md)

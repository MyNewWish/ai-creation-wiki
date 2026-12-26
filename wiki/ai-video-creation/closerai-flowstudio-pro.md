# closerAI flowStudio Pro: a canvas workstation joining cloud APIs, local ComfyUI and an agent (vendor description)

> Sources: 产品经理逛世界 / closerAI (WeChat), "closerAI flowStudio Pro万能全链工作台…", 2026-12-26
> Raw: [2026-12-26-closerai-flowstudio-pro](../../raw/ai-video-creation/2026-12-26-closerai-flowstudio-pro.md)
> Updated: 2026-12-26

## Overview

closerAI flowStudio Pro is a desktop **"full-chain content factory"** for AI image, video, audio and short-drama projects, made by the closerAI team. **This page reflects the vendor's own launch post.** It states no licence, source code or price, the download is a listing on the vendor's marketplace, and nothing here has been tested independently.

## What it claims to do

- **Infinite canvas.** Text, images, video, audio, storyboards, a web browser node, a 3D director stage and 3D characters are all nodes. **Links are real data flow**: a product image wired into an image node, a keyframe into a video node, a finished clip into the edit.
- **An agent that executes.** It reads the canvas and project state, creates nodes and links, calls the image, video and audio tools, reports failures and retries. Script, characters, references, storyboards and final shots can each be reviewed in stages.
- **Three ways to run models:**
  - **Cloud APIs:** any OpenAI-compatible provider via Base URL and key.
  - **Local or LAN ComfyUI:** import API-format workflows, with parameter, prompt and media mapping, queueing and result collection.
  - **Hybrid:** mix both within one project.
- **MiniMax H3 Studio.** All the [MiniMax H3](minimax-h3.md) generation modes, custom H3 ComfyUI workflows, and long videos built in locked segments with an ordered queue and resume of failed tasks.
- **Extras:** region-annotated image editing, a 3D director stage, panoramas, image-to-GLB character reconstruction, a multitrack editor and a music workstation.

## The eight-step short-drama path

1. Requirements
2. Script review
3. Asset design (characters, costumes, scenes, props)
4. Reference images
5. Storyboard
6. Keyframes
7. Shot generation
8. Edit and delivery

The vendor says plainly that it doesn't promise one-click perfect drama. Consistency still needs human review, but a bad shot can be redone from its asset or storyboard without restarting the project. That matches the staged workflows elsewhere in this wiki.

## Compared with open alternatives

Its pitch, a canvas plus an agent plus local and cloud models, overlaps with open-source tools such as [OpenTV](opentv.md), [Toonflow](toonflow-app.md) and [Video Canvas](video-canvas.md). Those let you read the code and run everything locally. Check the licence and pricing before committing a team.

## See Also

- [MiniMax H3](minimax-h3.md)
- [LiveVAE](livevae.md)
- [OpenTV](opentv.md)
- [AI video creation tools compared](ai-video-creation-tools-compared.md)

# Six video plugins for DeepSeek Harness (VideoCut, Remotion, HyperFrames, Generative Media, Seedance Art, Video Use)

> Sources: 华叔说AI (WeChat), "DeepSeek Harness 六大插件推荐", 2026-12-09 (one-infographic image post); GitHub metadata for name-matched repositories, collected 2026-12-27
> Raw: [2026-12-09-deepseek-harness-six-video-plugins](../../raw/ai-video-creation/2026-12-09-deepseek-harness-six-video-plugins.md)
> Updated: 2026-12-31

## Overview

An infographic recommends six plugins for **DeepSeek Harness (DSH)**, aimed at short-video and self-media creators who produce in batches. The post gives one line per plugin and **no links**. The likely-repository column below is this wiki's best match by name, **not confirmed by the post**, so check you have the right project before installing anything.

| Plugin | What the post says | Likely repository (name match, unconfirmed) |
|---|---|---|
| VideoCut | Editing plugin designed for Chinese creators | Agentchengfeng/chengfeng-videocut-skills (Apache-2.0, 3343 stars): a Claude Code Skills video-editing agent |
| Remotion | Batch-produce videos from a fixed template | Remotion, the React video framework (see [Cinetic](cinetic.md), [OpenMontage](openmontage.md)) |
| HyperFrames | One sentence → a video with motion effects, exported as MP4 | heygen-com/hyperframes (Apache-2.0, 114870 stars): "Write HTML, render MP4" |
| Generative Media | Toolbox for images, video and audio | calesthio/generative-media-skills (MIT, 298) or SamurAIGPT/Generative-Media-Skills (MIT, 92; uses the paid muapi.ai service) |
| Seedance Art | Idea → copy, storyboards and prompts | No clear match found |
| Video Use | Processes footage: removes pauses, adds subtitles, colour grading and effects | browser-use/video-use (MIT, 32804 stars): "Edit videos with coding agents" |

## The loop the post recommends

The post's real point is to **chain the tools into a workflow**: topic, production, publishing and then **review**. Pull your account data, see which topics and videos performed, and feed that back into the next scripts. For what actually drives views on AI animation Shorts, see [What drives views on AI cartoon Shorts](../content-tools/ai-cartoon-shorts-views-study.md). For agent-driven publishing across platforms, see [AiToEarn](../content-tools/aitoearn.md).

## Cautions

- **Thin source.** It's one-line descriptions with no testing, versions or links.
- **Check licences and costs per tool.** Remotion has its own licence terms for companies. Some generative-media skills call paid APIs.
- **Plugins run code.** Install only from the real repository; see [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md).

## See Also

- [dsh-image-gen](dsh-image-gen.md)
- [DSH Game Studio](../ai-game-creation/dsh-game-studio.md)
- [OpenMontage](openmontage.md)
- [Seven agent skills for explainer and motion video](seven-video-ai-skills.md)
- [DeepSeek Harness beyond coding: six plugins](../ai-coding-agents/dsh-six-non-coding-plugins.md): Windows control, Blender, decks, images, content ops, games
- [video-use](video-use.md): edits footage by reading word-level transcripts (~12KB) instead of frames, with a self-eval loop
- [dsh-im](../ai-coding-agents/dsh-im.md): control DeepSeek Harness from WeChat, Feishu, DingTalk, Slack, Telegram and more; approvals and /steer in chat
- [OpenDirector](opendirector.md): Apache-2.0 model-neutral video workbench where you and your agent edit the same project (Chat/Canvas, CLI, MCP, local models)

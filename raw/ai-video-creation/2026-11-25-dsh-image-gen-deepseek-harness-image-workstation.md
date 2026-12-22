# 1.7K Star！这个开源项目让 DeepSeek Harness 变成了图像工作站！ (1.7K stars: this open-source project turns DeepSeek Harness into an image workstation)

> Source: https://mp.weixin.qq.com/s/AgP1ca8-iblaSWigIMjGDg
> Collected: 2026-12-22
> Published: 2026-11-25 (WeChat account 开源星探)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Most content restates the README; the README snapshot is the primary source.

## Facts the wiki cites

- dsh-image-gen is a native image-creation plugin for DeepSeek Harness (DSH), by shanliuling, Apache-2.0. Over 1700 stars at the time; reached #8 on the GitHub Trending TypeScript daily list.
- DSH's native image generation was weak; to make or edit images in a conversation you had to switch apps or wire up APIs yourself.
- Batch in chat: e.g. five images for a Xiaohongshu note in a uniform Japanese hand-drawn style at 3:4; the agent splits it into five prompts; up to 10 images per request; one failure doesn't stop the rest; reports success X of Y with reasons.
- tldraw-based infinite canvas the agent can read: sketch to image (stick figure pose → anime swordsman), circle-to-edit (replace only the circled area, e.g. with an axe), combine references (duplicates de-duplicated).
- GIF: GPT Image 2.6 and other animation models; play speed 0.2× to 2×; frame timeline; per-frame comments then redraw the whole clip as a new version.
- 500+ prompt inspiration library (hand-drawn style handbook and the awesome-gpt-image-2 case set); cached locally, browsing costs no tokens.
- Studio workbench with all parameters, 1-4 candidates per run; multi-model side-by-side comparison; gallery; local ComfyUI with multiple named workflows; character consistency.
- Providers: Google Gemini, OpenAI Images, OpenAI Compatible, ByteDance Seedream, Aliyun DashScope, xAI Grok Imagine, 智谱 GLM-Image (Zhipu), local ComfyUI, and keyless ChatGPT, Grok and Google subscription channels.
- Requirements: stable DeepSeek Harness; Node.js ^22.19.0 or >= 24.0.0. Install with pnpm dsh plugin --profile web add dsh-image-gen@latest, or from GitHub, or a local clone; or ask the DSH agent to install it.

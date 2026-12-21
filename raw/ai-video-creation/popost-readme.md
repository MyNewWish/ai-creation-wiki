# Popost README (excerpt) and licence summary

> Source: https://github.com/PopostAI/popost (README.md, LICENSE, skills/popost/SKILL.md at commit febd2c6e234ec750cb753cd1b91e9a3fe4ad75b5, 2026-12-20)
> Collected: 2026-12-21
> Published: unknown

> **Note:** Popost uses Apache 2.0 plus additional restrictive terms from CLIPCAT AI LTD, and the README is mostly image galleries and marketing, so this is an excerpt: selected sections verbatim, the licence paraphrased.

## Bring viral image and video creation into your agent

Popost is a social content remake and creation Skill for **20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy**. Describe what you want in your agent and share the reference link, your topic, and your assets. For both videos and image posts, the agent analyzes the reference, creates your version, and delivers finished media and a project you can keep editing.

The project stays editable in Popost’s image-post and video editors. Tell your agent what to change, or open the editor to adjust the text, layers, and timeline yourself.

**Post to code.** Every post is made of elements you can edit as code. We want creating social videos and image posts to feel as simple as writing a document.

Remake a videoBring a new character, product, or topic to a reference’s look, structure, rhythm, and motion.Remake a carouselUse your own copy and visuals, with text, images, and layout you can keep editing.Save inspirationSave post links from supported platforms to My Inspirations for your next project.

## Post to code: create social content as easily as a document

**Once images and videos are generated, edits do not need to start from scratch.** Popost delivers finished media with an editable project: image posts have a canvas editor, and videos have Studio. Keep requesting changes in your existing conversation, or open the editor to adjust separate text, layers, layout, captions, and the timeline.

### Want to change a carousel? Edit it directly, without generating it again.

**Carousels open on the canvas.** Edit copy, replace images, change type and colors, move layers, and reorder slides before exporting.

A real carousel editing session: reference and remake side by side.

### Keep editing videos as easily as a document

In Studio, view the video code and edit elements, images, and text. Keep telling your agent what to change. Alongside MP4 export, you can bring the project into Jianying / CapCut for further editing.

Video Studio: edit elements, inspect code, and export to Jianying / CapCut.

| Content | Delivery |
| --- | --- |
| Video | Finished MP4, editable video project, and Studio editing entry |
| Images and carousels | Finished images, editable canvas and project; PNG, JPG, HTML, and other exports |
| Saved references | Links in your Popost account’s My Inspirations |

## 200+ viral content templates, ready to use

No reference link? Start with a template. The library combines 199 social image-post recipes with general-purpose layout templates, for 200+ in total. Find starting points for TikTok commerce, Instagram carousels, editorial layouts, and minimal designs. Pick a format and tell your agent about your product and topic, then keep creating and editing.

[Browse templates](./skills/popost/templates/) · [Read the social image-post catalog](./skills/popost/templates/community/README.md)

## Before you start

**What does it cost?**

Popost itself is free to use. Your local agent and model services have their own accounts and fees. For image generation, video generation, and text-to-speech (TTS), you can use Popost-hosted models, configure a supported service with your own API key, or use models available in your host agent. Share the service name and API documentation with your agent so it can set up the connection. [Provider guide](./skills/popost/references/providers.md)

**Which agents work?**

20+ AI agents, including Codex, Claude Code (CC), DSH, and WorkBuddy. Your agent needs to read Skills and run command-line tools. The installer finds the supported agents on your machine automatically and falls back to the shared ~/.agents/skills directory; use popost install --dir &lt;skills directory&gt; for an agent that keeps skills elsewhere. Keep working with your existing conversation and assets.

**Can I use video and image-post links from major social platforms?**

Popost currently supports links from TikTok, Douyin, Xiaohongshu, Instagram, X, YouTube, Threads, LinkedIn, Reddit, Bilibili, Lemon8, Kuaishou, WeChat, and Weibo. Run `popost link platforms` for the current list as more platforms are added. Available content depends on public access and the parser. Local videos, images, and screenshots also work.

**Can everything be edited directly?**

Separate text, layers, captions, and exposed timeline properties remain editable. Details baked into image or video pixels, such as a face or printed packaging, need an asset edit or regeneration.

**Do I need a Popost account?**

Local editing and export can work independently. Your agent guides you through connecting an account for hosted parsing, models, saved inspiration, and cloud sync.

## Keep Popost in your creative toolkit

If these are the kinds of posts you want to make, give the repository a **Star**. Next time a reference catches your eye, open your agent and send the link with your idea.

[⭐ Star Popost](https://github.com/PopostAI/popost) · [Install the Skill](#quick-start) · [Try the web app](https://popost.ai)

Share a reference and remake, request a template, or report a reproducible problem in [Issues](https://github.com/PopostAI/popost/issues). Examples, templates, and documentation contributions are welcome.

## Licence summary (paraphrased from LICENSE)

- Popost is made by CLIPCAT AI LTD, under Apache 2.0 plus additional terms that prevail where they differ.
- No permission needed: running and changing it, use for your own organization including paid client work and internal tooling, a single-organization deployment, publishing a fork under the same licence not for commercial gain.
- Commercial licence needed: offering Popost or derivatives to outside parties as hosted/managed/SaaS, or one installation with separate workspaces for two or more outside parties (whether or not you charge); selling or licensing it for a fee, alone or inside a product.
- User-facing Popost name, logo and copyright notices may not be removed.
- Outputs belong to the user, commercial use included; third-party model terms may apply; the user is responsible for rights to reference material.
- Contributors agree the licence may be made stricter or more permissive.

## Notes from skills/popost/SKILL.md

- Paid generation is tracked in production/fee-authorization.json; paid video commands keep --confirm --max-credits N; generated music only when the user asks in their own words and accepts the price.
- Requirements (README): Node.js ^20.19.0 or >=22.12.0; video production also needs FFmpeg and Chrome/Chromium.

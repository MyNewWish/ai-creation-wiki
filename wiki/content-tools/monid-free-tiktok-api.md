# Monid Free TikTok API: public TikTok data for agents, behind one third-party key

> Sources: Monid, "Free TikTok API: search, videos, comments for $0" product page, collected 2026-12-25
> Raw: [2026-12-25-monid-free-tiktok-api](../../raw/content-tools/2026-12-25-monid-free-tiktok-api.md)
> Updated: 2026-12-25

## Overview

Monid (monid.ai) sells API access to many data tools behind one key; it claims 5,200+ tools. Its **Free Social API** includes six **TikTok** endpoints that read **public** TikTok data for $0.00 a call:
- search;
- profile;
- an account's videos;
- video details;
- comments;
- transcripts.

You need a Monid key, but **no TikTok API key or developer account**.

**This is not TikTok's official developer API or Research API.** It's a third-party service reading public data, and it can't post, upload or log in. Everything here is the vendor's own claim, taken from a product page reached through a paid ad, and untested.

## Endpoints and limits

| Endpoint | Path | Returns | Paid-catalog price per call |
|---|---|---|---|
| Search | `/free/tiktok/search` | videos by keyword, posting window, sort order | $0.0003 |
| Profile | `/free/tiktok/profile` | followers, following, video count, likes, bio, verified flag | $0.00015 |
| Account videos | `/free/tiktok/videos` | latest posts with views, likes, comments, shares | $0.00015 |
| Video details | `/free/tiktok/video` | one video's stats, length, post time | $0.00015 |
| Comments | `/free/tiktok/comments` | top-level comments with likes and reply counts | $0.00047 |
| Transcript | `/free/tiktok/transcript` | full text plus timed segments | $0.00015 |

- **How to call it:** every endpoint is one POST to `https://api.monid.ai/v1/run` naming the provider `sft` and the endpoint path, and it returns JSON. For example, a search for one week's most-liked videos on a topic.
- **Free limit:** 50 calls an hour and 200 a day per workspace, shared with Monid's other free social endpoints, resetting at 00:00 UTC. Over the limit a call returns `RATE_LIMITED` and a wait time. Paid endpoints continue beyond the limit.
- **Example from the page:** a 92-second NASA video came back as 259 words in 29 timed segments.

## Where it could help

- **Researching formats before you remake them:** find the most-liked videos on a topic this week, then pull their transcripts and comments. It pairs with [Popost](../ai-video-creation/popost.md), which remakes a reference post from its link.
- **Tracking results after publishing:** check an account's latest post stats, alongside publishing hubs such as [麦田 Maitian](maitian.md), [AiToEarn](aitoearn.md) and [CreatorHub](creatorhub.md).

## Cautions

- **It's unofficial access.** Pulling TikTok data through a third party instead of TikTok's own APIs may conflict with TikTok's terms of service. It can also stop working whenever TikTok changes something. Check the terms before building a product or a client deliverable on it.
- **Treat a remote SKILL.md with care.** The page suggests telling your agent to "set up" Monid's SKILL.md from its website. That file loads instructions straight from a vendor's server, and the vendor can change them at any time. Read it first and pin a copy rather than following it blindly; see [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md).
- **Keep the key out of the repo and out of prompts.** Store it in an environment variable or a secrets manager.
- **Free tiers change.** The $0.00 price and the limits are the vendor's current marketing, and the free calls are a funnel into paid endpoints.
- **People's data:** profiles and comments belong to real people. Collect what the task needs and follow the privacy rules that apply to you.

## See Also

- [CreatorHub](creatorhub.md)
- [麦田 Maitian](maitian.md)
- [AiToEarn](aitoearn.md)
- [Popost](../ai-video-creation/popost.md)
- [Agent-skill supply-chain attacks](../ai-coding-agents/agent-skill-supply-chain-attacks.md)
- [Agent Reach](../ai-coding-agents/agent-reach.md): read-only CLI so coding agents can read Xiaohongshu, Bilibili, YouTube, Reddit and more, with fallback chains

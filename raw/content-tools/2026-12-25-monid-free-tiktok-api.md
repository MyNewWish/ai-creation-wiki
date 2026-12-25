# Free TikTok API: search, videos, comments for $0 | Monid

> Source: https://monid.ai/free-tiktok-api (ad-tracking parameters removed)
> Collected: 2026-12-25
> Published: unknown (product page; reached via a paid X ad)

> **Note:** A commercial product page; the copy is Monid's and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Claims are the vendor's own and not tested here.

## Facts the wiki cites

- Pitch: a free TikTok API for agents and developers; six endpoints at $0.00 a call; one Monid key, no TikTok API key, no TikTok developer account or app.
- Endpoints (listed paid-catalog price per call vs free): search /free/tiktok/search ($0.0003), profile /free/tiktok/profile ($0.00015), account videos /free/tiktok/videos ($0.00015), video details /free/tiktok/video ($0.00015), comments /free/tiktok/comments ($0.00047), transcript /free/tiktok/transcript ($0.00015).
- Each endpoint is one POST to https://api.monid.ai/v1/run with the provider sft and the endpoint path, answering in JSON. Example search body: query, limit 10, postedWithin this-week, sortBy most-liked.
- Limits: 50 free calls an hour and 200 a day per workspace, shared with the other free social endpoints; resets at 00:00 UTC; empty results that cost nothing don't count; over the limit the call is refused with RATE_LIMITED and a wait time; paid endpoints beyond the limit.
- Example transcript: a 92-second NASA video returned 259 words in 29 timed segments.
- Agent onboarding: the page suggests telling an agent to set up https://monid.ai/SKILL.md and then run a query.
- FAQ: it is not TikTok's official developer API or Research API; it is Monid's Free Social API reading public TikTok data (search results, profiles, videos, comments, transcripts); it does not post, upload or log in to a TikTok account.
- Monid claims 5,200+ tools behind one key, plus related TikTok scraper, comment scraper, MCP and transcript pages.

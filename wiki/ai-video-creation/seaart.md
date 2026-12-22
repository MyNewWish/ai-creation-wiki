# SeaArt (海艺互娱)

> Sources: L的出海笔记 (WeChat), "不造底模，成都游戏团队靠开源做到6500万用户", 2026-11-24
> Raw: [2026-11-24-seaart-open-source-models-65m-users](../../raw/ai-video-creation/2026-11-24-seaart-open-source-models-65m-users.md)
> Updated: 2026-12-22

## Overview

SeaArt (seaart.ai) is a closed, commercial AI image and video creation platform and community, built by Chengdu-based 海艺互娱. It does not develop its own foundation models. Instead it combines open-source base models with paid third-party model APIs, and competes on community, Remix, LoRA training and creator incentives. The platform itself is not open source. It makes money from subscriptions and generation credits on top of these models. The article is a business teardown ("每日一个 AI SaaS 拆解 · 第 15 期") based on the official site (captured 2026-11-21) and press reports. Its technical-architecture claims are explicitly the author's inference.

## Company

- **Founding.** Founded 2023 年 4 月. The founders previously shipped game titles for overseas markets (《小小蚁国》, over 36 亿元 in revenue). CEO 马飞 leads tech and algorithms; chairman 陈立 leads product and strategy.
- **Growth.** The product launched 2023 年 6 月 and was revenue-positive by 10 月 that year. By the end of 2025 it had 2500 万 monthly active users and about 1.5 亿元人民币 in revenue for the year. The team grew from 8 people to nearly 600.
- **Claimed scale.**
  - over 6500 万 registered users
  - over 3000 万 monthly visits
  - over 5000 万美元 in annual recurring revenue
  - over 90% of users outside China, mainly Japan, the US, Brazil and Russia
- **Funding.** A Series B of over 1 亿元 in 2026 年 7 月, joined by Visual China Group (视觉中国), read as a step toward licensed-asset and AIGC compliance.
- **Other products.** SeaSoul (digital-human social) and MoreShort (AI short drama).

## Open source or not?

- **The platform is closed.** SeaArt is a hosted SaaS, not an open-source project.
- **It is built largely on open models.**
  - Image LoRA training is "基于 Flux 和 SDXL 顶尖底模" (built on the Flux and SDXL base models).
  - Video LoRA training targets Wan 2.1 and HunyuanVideo.
  - Baidu Baike describes it as "整合开源模型做应用层平台" (an application-layer platform integrating open-source models), with R&D over 50% of revenue, spent on orchestration, workflows, LoRA training and product rather than base models.
- **It also resells closed models.** The model list includes GPT Image 2.6, Kling 4.0, Nano Banana 2.1, Seedance 2.5, Veo, Pixverse and Seedream 5.0 Pro. Open-weight models such as MiniMax H3 and Wan 3.0 sit alongside them. The article says "这里没有一个模型是海艺自己研发的" (none of these models were developed by 海艺).
- **One in-house model.** Its own 海艺绘画大模型 passed China's generative-AI service filing in 2024 年 5 月.
- **Hosted, not exclusive.** Users can run the same open models themselves. SeaArt charges for hosted convenience, the community and the higher usage tiers.

## How it makes money

- **Subscriptions.** Four tiers, at Black Friday prices billed yearly, per month:
  - Beginner 4.79 美元 (list 5.99)
  - Standard 23.99 美元 (list 29.99)
  - Professional 35.99 美元 (list 59.99)
  - Master 104.99 美元 (list 149.99)

  Third-party review sites record different prices, and SeaArt's FAQ says prices are currency estimates.
- **Stamina credits.**
  - Beginner gives 4000 a month and Standard 24000.
  - Costs vary by model, e.g. Z Image Turbo 20 per image and Wan 3.0 300 per video.
  - Free users get about 130 a day, with watermarks, public-by-default output and no top video models.
  - Paid tiers unlock concurrency, private generation, no watermark and unlimited generation on named models.
- **Community flywheel.** Remix turns every output into a reusable template. The site reports over 1.5 亿次 community interactions and over 200 万 creation assets (models, LoRAs, workflows, templates, agents). A Creator Incentive Program pays for original models, and top overseas creators are said to earn 3000 到 4000 美元 a month.
- **SEO.** Each feature has its own long-tail landing page (AI video generator, face dance, lip sync, upscaler, background removal…).

## The author's verdict

- **The community is a real moat**, not decoration. It is built from user relationships, community models and creator income, not model ownership.
- **Game-style operations drive retention:** daily stamina, Remix and incentives.
- **Going overseas is a viable path** for Chinese AI apps.

The costs:
- dependence on upstream models for both cost and capability
- copyright exposure
- the open question of how long its 超市的护城河 (the moat of a model supermarket) holds as open models get stronger and cheaper.

## See Also

- [MiniMax H3 (video model)](minimax-h3.md): one of the open-weight models SeaArt offers
- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [Anima](anima.md): open-weight 2B anime image model (non-commercial weights, commercial outputs)

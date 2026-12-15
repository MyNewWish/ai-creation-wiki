# 不造底模，成都游戏团队靠开源做到6500万用户

> Source: https://mp.weixin.qq.com/s/0nt9X8KJWUzQGX6eKCgnNw (WeChat article by L的出海笔记)
> Collected: 2026-12-14
> Published: 2026-11-24

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts and data points the wiki cites, paraphrased in English, plus 2 short quotes. Read the original at the source link above.

## Scope

Issue 15 of a daily AI SaaS teardown series. Data from seaart.ai (captured 2026-11-21) and press (NetEase, Tencent News, Baidu Baike, whathetech, saas.com.ai). Tech-architecture claims are the author's inference; prices float with FX and promotions.

## Company

- Operator: 海艺互娱, Chengdu, founded April 2023. CEO 马飞 (tech, algorithms), chairman 陈立 (product, strategy); both previously in overseas game publishing, on 《小小蚁国》 (36亿元+ revenue).
- Launched June 2023; revenue-positive October 2023. End of 2025: 25M MAU, 20M+ images and 500k+ videos a day, ~150M RMB revenue for the year. Team grew from 8 to ~600.
- Claimed: 65M+ registered users, 30M+ monthly visits, ARR over US$50M; 90%+ users overseas (Japan, US, Brazil, Russia).
- July 2026: Series B over 100M RMB with Visual China Group (视觉中国) joining, read as a move toward licensed assets and AIGC compliance.
- Other products: SeaSoul (digital-human social), MoreShort (AI short drama).
- Homepage tagline: one-stop AI creation platform and community; create, remix and share.

## Models and features

- Homepage model cards: GPT Image 2.6, Kling 4.0, Nano Banana 2.1, Seedance 2.5, MiniMax H3, Wan 3.0, Seedream 5.0 Pro. "这里没有一个模型是海艺自己研发的".
- AI Models section also lists Veo, Pixverse, Krea, Flux AI and others: a "model supermarket".
- Image tools: generator, upscaler, filters, eraser, background removal. Video: generator, face dance, multi-angle camera, lip sync, reference-to-video. Most have a Remix button that turns others' work (prompt, params) into a template.
- Training page: Quick Training, Image LoRA (on Flux and SDXL base models), Video LoRA (for Wan 2.1 and HunyuanVideo); Creator Incentive Program pays for original models.
- Baidu Baike: no in-house foundation model; it "整合开源模型做应用层平台", R&D over 50% of revenue (orchestration, workflows, LoRA training, UX). Own 海艺绘画大模型 passed China's generative-AI filing in May 2024. No full model list or inference architecture published.

## Pricing (official mall page, 2026-11-21, Black Friday 40% off, yearly billed per month)

- Beginner $4.79 (list 5.99), Standard $23.99 (29.99), Professional $35.99 (59.99), Master $104.99 (149.99).
- Credit unit Stamina: Beginner 4000/month, Standard 24000. Examples: Z Image Turbo 20 per image, Wan 3.0 300 per video.
- Free tier ~130/day (about 20 images), watermarked, public by default, no top video models (whathetech, 2026-11-15). Paid tiers add concurrency, private generation, no watermark; Standard+ unlimited on named models; Master unlimited Seedance/Kling/Wan/MiniMax video.
- Third-party sites record different prices; SeaArt's FAQ says prices are FX estimates, checkout is final.

## Growth

- SEO: a long-tail landing page per feature (video generator, face dance, multi-angle camera, lip sync, multi-image reference, upscaler, background removal).
- Community: Explore Creations shows author and Remix counts. Site claims 150M+ interactions and 2M+ creation assets (models, LoRAs, workflows, templates, agents); author cites 1M+ community models.
- Top overseas creators reportedly earn US$3000–4000/month; an OPC one-person-company incubator in Sichuan Tianfu New Area in 2026.

## Author's verdict (paraphrased)

- Community is a real moat, not decoration: user relationships and creation assets matter more once models are commodity APIs.
- Game-style ops (daily stamina, Remix, templates, incentives) drive retention.
- Going overseas is a realistic path for Chinese AI apps.
- Costs: dependence on upstream models for cost and capability; copyright risk; open question how long a model supermarket's moat holds as open models get stronger and cheaper.

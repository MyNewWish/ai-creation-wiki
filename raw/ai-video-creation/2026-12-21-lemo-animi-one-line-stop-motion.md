# 一句话拍出动画片，这个 Codex 插件直接封神

> Source: https://mp.weixin.qq.com/s/KTDDHZy-srzERKznVahP6Q (WeChat article by 极客之家)
> Collected: 2026-12-21
> Published: 2026-12-21

> **Note:** The full article is copyrighted by its author and is not reproduced here. This file keeps the facts the wiki cites, paraphrased in English, with names and numbers verbatim.

## Facts

- lemo-animi: open-source Codex plugin; one sentence makes a stop-motion short; sample films about a minute long with complete stories. About a month old with 几百个 Star (a few hundred stars).
- Materials: 黏土 clay, 纸艺 papercraft, 铁皮 tin, 羊毛毡 felt, 纸板箱 cardboard, 木偶 puppet, 钩织 crochet, 拼布 patchwork; Chinese narration and subtitles available.
- Example prompt: a forty-second felt stop-motion about a hedgehog who stored the wrong fruit for winter.
- No video generation model; image generation draws, code moves things frame by frame; visible stepped motion with small pauses. Score from real instrument samples; footsteps and collisions have their own effects.
- Clay sample 《波波的煎饼》 (a penguin selling pancakes); puppet sample 《灯下》.
- Requirements: macOS and Linux, not Windows; ffmpeg and Python 3.11 to 3.13 or uv; first run downloads about 1.7GB. The author used GPT-6.3 Astra at High reasoning or above, per the official recommendation (the README at commit 13f1184 names GPT-6.2 Sol/Astra).
- Author's three idiom films, each 40 s, landscape, Chinese narration, endings deliberately changed: 画龙点睛 in papercraft (the dragon sneaks off the wall to dot its own eyes), 精卫填海 in crochet (the bird paves a shell path home for lost fish), 愚公移山 in puppet (the mountain gets itchy and walks away). Tip: results are better when the story suits the chosen style; Chinese idioms work well as short-film scripts.
- Review: pause on a frame, press Enter, write a note (e.g. the hedgehog's feet slide); the agent replied that it pinned the feet and holds each landing for 2 frames. It waits up to half an hour; notes are saved locally to continue later.
- Cautions: narration via Microsoft Edge online voices sends text to Microsoft; licence CC BY-NC — free non-commercial with credit, commercial needs a licence. Token use is modest compared with per-second video models.

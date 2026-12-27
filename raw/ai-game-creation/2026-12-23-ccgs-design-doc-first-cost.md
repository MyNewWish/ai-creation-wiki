# 4.3万+ Star！把Claude Code变成游戏工作室 (Game Studios: design doc first, at a cost)

> Source: https://mp.weixin.qq.com/s/Yxm4LqJEjCPO6wWKjZPLZg
> Collected: 2026-12-27
> Published: 2026-12-23 (WeChat account 阿棠Nora; image post with caption)

> **Note:** The post is the author's copyright and is not reproduced. This excerpt paraphrases the caption in English, keeping names and numbers. Images were not stored. The benchmark is attributed to "有评测显示" without a named source.

## Facts the wiki cites

- Claude Code Game Studios has over 4.3 万 GitHub stars. Instead of coding from an idea, it forces the AI to write a one-page design doc first.
- Example: a Frogger-style road-crossing game. From one gameplay idea the template fills in controls, visuals and selling points; assumptions such as arrow-key grid hops and keys 1 to 4 switching four seasons are marked guessed for you to confirm.
- After the design doc it generates an HTML prototype that opens in a browser with no engine; characters and vehicles are drawn in code; a self-check report shows which features passed and where the evidence screenshots are.
- The self-check only catches hard failures (won't open, a missing button), not feel or fairness of traffic; the report ends with "Not yet played by a person".
- Godot and Unity are supported; the template ships 49 agent roles.
- Benchmark cited: the same small game took bare Claude Code 38 秒 and about 0.15 美元, and the template 19 分钟 and about 5 美元; the extra time and money go to the design doc, task breakdown and acceptance screenshots.
- Verdict: to test a small idea in ten minutes, let the AI write code directly; if you'll polish a system for weeks and fear forgetting early decisions, the template pays off.

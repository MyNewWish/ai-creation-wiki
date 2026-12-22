# 推荐一个自媒体运营系统开源项目 (An open-source self-media operations system)

> Source: https://mp.weixin.qq.com/s/L1LvZKh31P5csarwOilCJQ
> Collected: 2026-12-22
> Published: 2026-11-19 (WeChat account Ollana)

> **Note:** The full article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping names and numbers. Where it restates the README, the README snapshot (maitian-readme) is the primary source.

## Facts the wiki cites (the article's own assessment)

- Strengths listed: grew from a real daily workflow (README section of platform pitfalls); restrained semi-automatic design; zero npm dependencies (package.json has no dependencies; only Node built-ins such as node:sqlite, node:http, child_process and global WebSocket), so no dependency hell or supply-chain risk; platform adapters live in the Chrome extension, so a platform redesign needs one extension update for all users; a complete loop from publishing to links, data, review, attribution and notification, where many tools only do one-click distribution; graded onboarding: L1 data only (30 minutes), L2 distribution (another hour), L3 conversion (depends on your site); one-line installer with wizard and four double-click launchers for Windows; MIT.
- Real mouse clicks via CDP (cdp.click) rather than element.click(), to lower the chance of being detected as automation. The dedicated Chrome starts with remote-debugging port 9333.
- Weaknesses listed: tied to macOS (Windows is community-adapted; at the time of the article Windows autostart was not adapted and Task Scheduler had to be used; no official Linux path); needs an always-on Mac with a dedicated Chrome, unsuitable for headless cloud servers, and sleep or network loss directly affects publishing and collection; depends on platform page structure, so inherently fragile when platforms redesign; semi-automatic, the four domestic platforms need a human click; platform compliance and anti-abuse risk from automating creator back-ends, consequences on the user; single-user design with one web password, no accounts or permissions, unsuited to teams; light engineering: no unit-test directory, no CI workflow, no formal versioned releases at the time; many preconditions (NAS/local folder layout, final cut named 成片.mp4, two cover ratios, faststart encoding, fixed Markdown sections), anything else is blocked by validation; no built-in backup or import/export for the SQLite data; conversion tracking is not out of the box, your own site must implement the src/site.mjs interface (the author's example is their own course site).
- Stack: Node.js ≥ 22.5 for built-in node:sqlite; pure ESM; native HTML/CSS/JS served directly, no build step; Feishu webhook cards, Bitable API and verification-code login; cloudflared tunnel and Cloudflare Access JWT; iOS Scriptable widget; macOS launchd, Windows Task Scheduler.
- Suitable for: one person publishing to six or seven platforms.

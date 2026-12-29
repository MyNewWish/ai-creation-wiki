# GitHub上又一开源Harness项目火了：支持飞书、微信、钉钉、企业微信、QQ等 (dsh-im: drive DeepSeek Harness from chat apps)

> Source: https://mp.weixin.qq.com/s/FQ3nyeTpOf7aDeNmnYaEVQ
> Collected: 2026-12-29
> Published: 2026-12-29 (WeChat account 冰河技术)

> **Note:** The article is the author's copyright and is not reproduced. This excerpt paraphrases the facts the wiki cites in English, keeping numbers, names and commands verbatim. GitHub metadata collected 2026-12-29: xmanrui/dsh-im, 4255 stars, MIT, created 2026-08-14, last push 2026-12-29.

## Facts the wiki cites

- Motivation: running DeepSeek Harness on an always-on machine, the author loses track of stuck tasks, errors and pending confirmations once away from the computer; rather than another app, use the chat apps already open all day.
- dsh-im is a DeepSeek Harness plugin that adds an IM bot panel in settings and connects chat-platform bots to the local Harness: send a message in chat, the computer runs it, results come back to chat.
- Channels: WeChat, Feishu, DingTalk, WeCom, QQ, Slack, Telegram, Discord, WhatsApp; experimental WeCom app and Matrix channels; iMessage on macOS. An AI Office Connector lets the local Harness connect out to the public internet, so you can message in without a public IP.
- Setup: Feishu, DingTalk, WeCom and QQ create the bot by QR scan (Feishu also requests permissions); WeChat by QR scan via Tencent iLink long polling; Slack via a preset App Manifest plus two tokens; Telegram and Discord with one bot token; WhatsApp by QR device linking.
- Display: Feishu is best (live stream or live process card showing tool calls); DingTalk streams via AI Card; WeChat shows "typing" but splits final answers into 1800-character chunks; non-streaming platforms edit the same message repeatedly to show progress.
- Multiple bots per channel, each with its own credentials, workspace, model and bound session; a test-connection button sends a test message without calling the model.
- Slash commands: /new, /stop, /steer to add requirements mid-run, /models and /model, /workspace, /session; /menu gives clickable menus in Feishu, DingTalk, WeCom and QQ. New messages during a run queue by default, or can be set to interject.
- Approvals in chat: reply approve or reject; the web and chat sides both work, whichever is first wins. iMessage, email and AI Office channels don't take approvals yet.
- Images: JPEG, PNG, WebP and GIF-as-file; up to 30MB per original and 20 per message, compressed to under 5MB each before the model. Generated files can be sent back as attachments.
- Group chats (WhatsApp, Feishu, Telegram, Discord, Slack, QQ): the bot can save group messages and attachments, rolling 14 days by default, without replying; @-mention it later to summarise or read files. A context-enhancement switch (off by default) passes source and sender info so the model knows who said what.
- Secrets and tokens go only to the local Harness Host's credential store and are never returned to the browser; DM and group allowlists and command permissions; failure diagnostics with a reference number.
- Install (needs a running DSH, Desktop or dsh web): `dsh plugin --profile desktop add -w @xmanrui/dsh-im` or `dsh plugin --profile web add -w @xmanrui/dsh-im`, restart, then Settings → IM bots. Preview installer: `npx -y github:xmanrui/dsh-im install`; npm stable recommended.
- Author's verdict: wide channel coverage with documented details per channel; secrets stay local; actively maintained. Downsides: tightly bound to DSH, baseline DSH 0.2.1-rc.2, with no compatibility for older DSH, while DSH is still in preview; WeChat experience is weak (iLink polling, 1800-character chunks); documentation is overwhelming.
- Warning: it is third-party code running on your machine; have an AI review the source before installing. The author recently installed another plugin that showed an ad pop-up asking for a star on the author's new project.

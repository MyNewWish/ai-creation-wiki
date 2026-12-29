# dsh-im: remote-control DeepSeek Harness from WeChat, Feishu, DingTalk, Slack, Telegram and more

> Sources: 冰河技术 (WeChat), "GitHub上又一开源Harness项目火了：支持飞书、微信、钉钉、企业微信、QQ等，太强了！", 2026-12-29 (hands-on); GitHub metadata, collected 2026-12-29
> Raw: [2026-12-29-dsh-im-chat-apps-remote-control](../../raw/ai-coding-agents/2026-12-29-dsh-im-chat-apps-remote-control.md)
> Updated: 2026-12-29

## Overview

**dsh-im** (xmanrui/dsh-im, MIT, 4255 stars at collection) is a **DeepSeek Harness (DSH) plugin that turns the chat apps you already use into a remote control** for a Harness running on an always-on machine. You send a message, the computer runs the task, and the result comes back to the chat. It solves a familiar problem: once you leave the desk, you can't see whether a long task is stuck, has failed, or is waiting for your approval.

- **Channels.** WeChat, Feishu, DingTalk, WeCom, QQ, Slack, Telegram, Discord and WhatsApp. There are experimental WeCom-app and Matrix channels, plus iMessage on macOS.
- **No public IP needed.** An **AI Office Connector** makes the local Harness connect out, so messages can reach it from outside.
- **Setup by QR scan** for Feishu, DingTalk, WeCom, QQ, WeChat and WhatsApp. Slack uses an App Manifest plus two tokens, and Telegram and Discord need one bot token each.
- **Multiple bots per channel,** each with its own credentials, workspace, model and session. A test button checks the link without calling the model.

## Controlling tasks from chat

- **Slash commands:**
  - `/new` starts a new session and `/stop` halts the current task.
  - **`/steer`** adds requirements to a running task.
  - `/model` and `/workspace` switch model and folder, and `/session` binds the chat to an old session.
  - `/menu` gives tappable menus in Feishu, DingTalk, WeCom and QQ.
- **Queue or interject.** New messages queue during a run by default, or can be fed in as extra instructions.
- **Approvals in chat.** Reply approve or reject; whichever side answers first, web or chat, wins. iMessage, email and AI Office don't support approvals yet.
- **Files both ways.**
  - Send images: up to 20 per message and 30MB each, compressed to under 5MB before they reach the model.
  - Receive generated files back as attachments.
- **Group memory.** In WhatsApp, Feishu, Telegram, Discord, Slack and QQ groups, the bot can quietly keep 14 days of messages and files. @-mention it later to summarise them. An opt-in switch tells the model who said what.

## How each app feels

The difference between channels is in how replies are displayed, not in setup:
- **Feishu is best.** It can show a live stream or a live process card that shows each tool call.
- **DingTalk** streams through AI Card.
- **WeChat is weakest.** It uses Tencent iLink long polling and **splits long answers into 1800-character chunks**.

## Security and caveats

- **Secrets stay local.** Tokens go only to the local Harness Host's credential store and are never sent back to the browser. DMs and groups have separate allowlists and command permissions, so strangers can be ignored.
- **Version lock-in.** It needs DSH 0.2.1-rc.2 or newer, older DSH won't be supported, and DSH itself is still in preview. Expect breakage when the two upgrade together; think twice before production use.
- **It's third-party code with remote access to your machine.** The reviewer advises having an AI read the source before installing. Another DSH plugin they installed showed an ad pop-up asking for GitHub stars. Chat remote control widens your attack surface, so keep allowlists tight. See [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md).
- **Install:** `dsh plugin --profile desktop add -w @xmanrui/dsh-im` (or `--profile web`), restart, then open Settings → IM bots. Prefer the npm stable release to the GitHub preview installer.

## For creators

Pair it with the [always-on AI employee](always-on-ai-employee-guide.md) pattern: scheduled research or render jobs on a home machine report to your phone, and you approve risky steps from chat. [Alma](alma.md)'s "needs you" notifications solve the same problem.

## See Also

- [DeepSeek Harness beyond coding: six plugins](dsh-six-non-coding-plugins.md)
- [Six video plugins for DeepSeek Harness](../ai-video-creation/deepseek-harness-video-plugins.md)
- [Always-on AI employee guide](always-on-ai-employee-guide.md)
- [Alma](alma.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)

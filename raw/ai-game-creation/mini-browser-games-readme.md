# mini-browser-games README (excerpt) and quality docs

> Source: https://github.com/wangzifan396-wzf/mini-browser-games (README.md, RATING_STANDARD.md, GAME_TIERS.json, docs/csdn-vibe-coding-game-quality-audit.md at commit 02106d2f52963fdaace080280b9f065f885d77b0, 2026-10-23)
> Collected: 2026-12-21
> Published: unknown

> **Note:** MIT-licensed repository. The README is 62 KB, mostly a per-game catalogue; this file keeps its introduction, run notes and project notes verbatim, plus a paraphrased summary of the rating standard, tier counts and the quality-audit write-up.

## README introduction (verbatim)

开源网页游戏与桌面游戏合集。根目录保留 **106 款活跃单文件 HTML 游戏 + 18 款历史归档**，可在线或离线游玩；另有《星团大作战》Windows 1.0.0 正式版，以及独立展示的《回声禁区》测试版。质量优先：重复内容退出维护，不以换皮关卡凑数量。

[打开在线合集](https://wangzifan396-wzf.github.io/mini-browser-games/) · [下载星团大作战 1.0.0](https://github.com/wangzifan396-wzf/mini-browser-games/releases/tag/sca-v1.0.0) · [完整更新日志](CHANGELOG.md)

## 推荐先玩

按你想玩的类型选，不必先翻完整目录：

| 想玩什么 | 入口 | 从这里开始 |
| --- | --- | --- |
| 吞噬竞技 / 好友联机 | [星团大作战 1.0.0 · Windows](https://github.com/wangzifan396-wzf/mini-browser-games/releases/tag/sca-v1.0.0) | 十种模式，可独自挑战 AI 或与朋友建房；LAN 自动发现，异地需自部署服务。免安装可选便携 ZIP |
| 卡牌肉鸽 | [山海伏魔录](https://wangzifan396-wzf.github.io/mini-browser-games/shan-hai.html) | 选行者、组牌、拿遗物，在分支事件和首领间做构筑取舍 |
| 放置经营 | [星炉工坊](https://wangzifan396-wzf.github.io/mini-browser-games/starforge-idle.html) | 经营生产链、研究和远航，逐步进入战斗、装备与重启循环 |
| 自由创作 / 音乐 | [脉冲音乐室 · 自由编曲](https://wangzifan396-wzf.github.io/mini-browser-games/pulse-studio.html) | 自己写旋律、复制变奏、安排整曲；可保存完整工程、分享工程码和导出真正的 WAV |
| 自由建厂 | [微型流水线 · 开放工区](https://wangzifan396-wzf.github.io/mini-browser-games/tiny-factory.html) | 种子矿区与自主产线；公平汇流、暂停搬迁、独立筛选配置和堵塞诊断，旧合同保留 |
| 回合潜入 / 撤离 | [回声禁区 · 测试版](https://wangzifan396-wzf.github.io/mini-browser-games/development/echo-expedition.html) | 看敌人预告避险，权衡载重与撤退；可自由搜刮或完成灯塔行动链，当前仍在打磨 |
| 塔防构筑 | [芽阵前线](https://wangzifan396-wzf.github.io/mini-browser-games/garden-front.html) | 选择植物和本局进化，针对不同敌人与挑战词条调整阵地 |

想找其他类型？[查看完整目录](#游戏总览)。星团的[历史单 HTML 版](https://wangzifan396-wzf.github.io/mini-browser-games/ball-arena.html)与桌面联机版分开维护，不能把网页版当作 Windows 联机客户端。

## 快速开始

- **直接玩网页**：[打开在线合集](https://wangzifan396-wzf.github.io/mini-browser-games/)，或下载源码后双击 `index.html` / 任意根目录游戏 HTML。单文件游戏无需构建、Node.js 或后端；手机支持情况以各游戏为准。
- **双击玩桌面版**：[下载星团大作战 1.0.0](https://github.com/wangzifan396-wzf/mini-browser-games/releases/tag/sca-v1.0.0)。安装版可选安装位置；便携 ZIP 要完整解压后运行 `StarClusterArena.exe`，不需要额外安装 Node.js。
- **开发或自部署**：见[前后端扩展项目](#前后端扩展项目)与[源码运行说明](#如何运行)。互联网好友房需所有人连接同一台已部署的 HTTPS/WSS 服务，不包含免费公共服务器。

## 最新更新

- **2026-10-23**：音乐室升级自由编曲与 WAV 导出；开放工厂修复物流、搬迁和配置；冻结 9 款重复作品，乐园降至 C。
- **2026-10-16**：星团大作战 1.0.0 正式发布；重新整理推荐、下载入口、简介和标签。
- **2026-10-05**：回声禁区新增灯塔行动链与敌人角色；修复背包装备效果、自走棋攻速和存档兼容等问题。

[阅读完整更新日志与历史记录 →](CHANGELOG.md) · [自由编曲设计与测试](docs/pulse-composer-qa.md) · [去同质化依据](docs/curation-2026-10-23/README.md)

## 前后端扩展项目

| 项目 | 技术与内容 | 启动方式 |
| --- | --- | --- |
| [Star Cluster Arena（星团大作战）](https://github.com/wangzifan396-wzf/mini-browser-games/blob/main/star-cluster-arena/README.md) | 1.0.0 正式版：十模式同源单人 / 好友联机，Windows 安装与便携版；支持 LAN 和自部署 HTTPS/WSS 异地房间，不附带公共服务器 | 进入 `star-cluster-arena/` 后运行 `node backend/server.mjs`；普通玩家从 [1.0.0 正式版下载](https://github.com/wangzifan396-wzf/mini-browser-games/releases/tag/sca-v1.0.0) 下载 Windows 成品 |
| [Starforge Nexus（星炉工坊）](https://github.com/wangzifan396-wzf/mini-browser-games/blob/main/starforge-nexus/README.md) | `starforge-idle.html` 的前后端高性能版本；WebGL2 程序化星炉、30Hz 固定模拟、GPU 缓存、DOM 降频与高刷新率动画 | 进入 `starforge-nexus/` 后运行 `node backend/server.mjs`；Windows 可直接双击 `start.cmd` |

## 项目宣传片

- [横版 V2 高清宣传片](https://github.com/wangzifan396-wzf/mini-browser-games/blob/main/promo-video/deliverables/mini-browser-games-promo-v2-hq-captioned.mp4)：93 秒，重点展示《星团大作战》和《星炉工坊》，并快速覆盖动作、肉鸽、塔防、MOBA、卡牌与益智代表作。
- [宣传片工程](https://github.com/wangzifan396-wzf/mini-browser-games/blob/main/promo-video/README.md)：包含实机逐帧采集、AI 中文配音、原创 BGM、字幕、混音、横竖版渲染与自动验收脚本。

宣传片使用 1920×1080 高质量实机画面、深沉中文男声和 H.264/AAC 编码；完整无字幕版和分轨素材可由工程脚本在本地重新生成。

## 如何运行

直接双击任意 `.html` 文件即可。若浏览器在本地文件模式下限制存档，建议在项目目录启动本地服务：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/文件名.html`，例如 `http://localhost:8000/ball-arena.html`。

## 项目说明

- 仓库保留 124 款自包含 HTML 游戏：106 款活跃作品、18 款历史废案；默认在线目录只展示活跃作品。
- 根目录单 HTML 游戏不依赖构建工具、后端服务或外部素材，归档作品仍可通过原在线地址访问；前后端与桌面项目的运行要求另见各自说明。
- 各游戏存档互相独立；网页版主要使用浏览器 `localStorage`，桌面版使用用户应用数据目录，升级前建议导出备份。
- 推荐使用最新版 Chrome、Edge、Firefox 或 Safari。
- 项目采用 [MIT License](LICENSE)。

## Paraphrased notes from other files

- GAME_TIERS.json tier counts: SSS 3, SS 6, S 18, A 78, B 0, C 1, D 0, E 18 (archived). Active = 106.
- Flagship picks in the README: 星团大作战 (agar-like eating arena, ten modes, Windows 1.0.0 with LAN and self-hosted HTTPS/WSS rooms), 星炉工坊 (idle production chains), 山海伏魔录 (card roguelike), 芽阵前线 (tower defence), 符文自走棋 (auto chess), 脉冲音乐室 (free composition with WAV export).
- RATING_STANDARD.md: six weighted dimensions — core fun and decision density 30, content volume and variation 25, replay and long-term structure 15, input feedback and presentation 15, desktop/touch experience and stability 10, originality 5. Automated results can only prove content, rules, compatibility and stability; they cannot by themselves award S/SS/SSS. SSS needs at least two complete manual long playthroughs. Homogeneity checks compare what the player actually does; games where one layout or answer works across every level, or levels that only rename the same rules, are demoted (E reasons in README, e.g. "12 关只有 3 套规则，每组四关仅更名", "同一布局覆盖 12 城，第一年全部三星").
- docs/csdn-vibe-coding-game-quality-audit.md (author's own CSDN write-up, MIT repo): the games were made with Vibe Coding; after ~100 games the problem became not whether AI can write it but whether it really works. Two layers: (1) whole-repo smoke audit with Playwright at desktop 1440×900 and mobile 390×844 — HTTP status, pageerror, console errors, viewport meta, horizontal overflow, visible canvas/controls, find a start button; result as of 2026-07-18: 200 pages, 0 load/JS/console failures, 0 overflows, 17 "weakPages" heuristic candidates. (2) per-game deep regression when promoting to S: real drags/swipes/keys, level and boss data, win/lose/retry, stars and progression, old-save migration, field clamping, cross-device save codes, mobile dialogs. Tests must drive real input (mouse.move/down/up) not call internal functions — caught a physics game whose projectile was created static and never launched. Save tests: old data readable, export/import round trip, out-of-range fields clamped, resume last safe checkpoint. After AI writes code, switch it to a reviewer role with fresh questions (first entry, mid-run refresh, last level same settlement path, old saves missing new fields, mobile dialog overflow). Automation cannot say whether a game is fun; AI output is a candidate implementation to test. Starter advice: fix one desktop and one mobile viewport; log page and console errors; run one real core action; save desktop and mobile screenshots; export/clear/import save regression; add every real bug as a permanent test.

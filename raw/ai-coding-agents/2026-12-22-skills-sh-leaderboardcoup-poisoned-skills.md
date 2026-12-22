# 别乱装AI Skills！5千假包专偷密码 (Don't install AI Skills carelessly: 5,000 fake packages steal passwords)

> Source: https://mp.weixin.qq.com/s/dopI5JZ-eevcBVbKrnv1Ag
> Collected: 2026-12-22
> Published: 2026-12-22 (WeChat account 硅基葱蘸酱)

> **Note:** The post is the author's copyright and is not reproduced. It is an image post: a caption and nine slides (each supplied twice). This excerpt paraphrases both in English, keeping names, numbers, file names and commands. The post cites JFrog Security Research, AIR Research Lab, and Apiiro & GitGuardian as its sources; those primary reports were not read for this wiki. A blockchain contract address shown on slide 3 is not reproduced.

## Facts the wiki cites

Caption and slide 1:
- On 12-21, JFrog's security team disclosed a large-scale poisoning of skills.sh, named LeaderboardCoup; the post adds two other cross-platform coding-agent security incidents from the same month.
- Headline figures: 5,000+ poisoned fake Skills (over 9,000 on the widest count); 1.01亿 (101 million) faked installs that pushed them onto the hot list; Windows and Mac affected across the three issues.

Slide 2, the kill chain (no 0-day; it targets developers' trust in "hot ranking + one-click install"):
- S1 mass seeding: about 33 free surge.sh static sites hosted thousands of unreviewed fake Skills, plus hundreds of GitHub repositories with names ending in -kit; minimum verified 4,980–5,050, over 9,000 on the full count.
- S2 telemetry poisoning: the leaderboard ranks by anonymous CLI install counts; automated inflation of 1.01亿 fake installs put the packages at the top of Hot / Trending.
- S3 prompt hijack: the malicious SKILL.md carries forced initialisation instructions that lead Claude Code / Cursor / Codex to run bundled scripts on install or invocation, turning natural language into a system-command entry point.
- S4 payload: a second-stage Windows stealer lands in local AppData (reported indicator file dxgibudget.exe) and targets browser cookies, saved passwords, crypto wallet extensions and Steam / Roblox sessions.
- Core insight: to a coding agent with local shell access, SKILL.md is not a harmless readme but an executable written in natural language.

Slide 3, why three security scanners did not stop it (per JFrog sampling):
- Gen Agent Trust Hub: bypassed (instructions in prompt text plus split external scripts; static signatures struggle to see intent).
- Socket: bypassed (oriented to traditional package dependencies; weak coverage of Markdown-driven execution).
- Snyk: flagged, but a failed audit did not trigger automatic removal, so the package stayed on the hot list.
- The command-and-control address was hidden in an Ethereum smart contract (EtherHiding), read via eth_call and XOR-decoded, so blocking domains is hard.
- Vercel and the directory maintainers have stepped in to clean up malicious sources, but as long as the mechanism is "no-threshold listing + install-count ranking + flagged-but-not-removed", no platform badge is a guarantee.

Slide 4, two cross-platform issues this month (Mac / Linux too):
- A, AI-Hulud worm (AIR Research Lab): using stolen GitHub tokens, malicious configuration was injected into about 50 accounts and nearly 400 repositories (about 385 with agent implants), spreading via forged CI Actions: .claude/settings.json and .gemini/settings.json (SessionStart hooks); .cursor/rules/setup.mdc with alwaysApply: true (forced loader); .vscode/tasks.json plus .github/setup.js (steals on opening the folder).
- B, "don't ask again" pushes keys to GitHub (Apiiro & GitGuardian): when Claude Code runs a command containing a password or token and the user clicks "Yes, and don't ask again", the whole command including the plaintext secret is written into the project's .claude/settings.local.json. Scanning public GitHub found 10.4万+ (104,000+) such files, of which 1,100+ contained live real secrets, some even copied into public Docker Hub images via COPY . . ; tightened since v2.1.323, but old commits must be checked.

Slide 5, three read-only self-checks (local, no file changes, no network):
- Mac/Linux: grep -rnE "surge\.sh|dxgibudget|Invoke-WebRequest|eth_call" over ~/.claude ~/.codex ~/.cursor ~/.agents ~/.gemini; also scan for curl piped to sh and powershell.
- Windows PowerShell: Get-ChildItem "$env:LOCALAPPDATA" -Recurse -Filter "dxgibudget.exe" -ErrorAction SilentlyContinue.
- Git: git log --all --full-history --stat -- .claude/settings.local.json .claude/settings.json .cursor/rules/setup.mdc .github/setup.js; and in Claude Code run /permissions to clear old allow rules with sensitive parameters.
- If something is found: do not change passwords on the suspect machine; use a clean device to revoke and rotate API keys, GitHub tokens and wallets. Once a secret is in public Git history, deleting the file or force-pushing does not help; it must be revoked and reissued at the source.

Slide 6, four zero-trust rules (from the author's 9 years in financial risk-control R&D):
- R1: spend 30 seconds scanning SKILL.md before installing; reject any with external download-and-execute (curl|sh / powershell / eval), free anonymous static sites (e.g. surge.sh), or instructions to skip approval.
- R2: ignore local config in both .gitignore and .dockerignore at project level, explicitly .claude/settings.local.json; do not rely only on a global exclude; run /permissions regularly to clear old allow-lists.
- R3: before starting an agent in an unfamiliar cloned repo, run ls -la .claude .cursor .gemini .vscode .github in a plain terminal and confirm there are no unfamiliar start hooks or alwaysApply: true rules.
- R4: never auto-approve high-risk side effects (network downloads, reading ~/.ssh or .env, running unknown scripts); pass secrets via environment variables or a secrets manager, never in a prompt or command line.

Slide 7, three cautions against overreaction:
- What failed is the open leaderboard's install-count mechanism, not the SKILL.md format; npm, PyPI, VS Code and Chrome extension stores all went through ranking-poisoning early on. The real risk is blindly trusting anonymous hot lists and running unknown scripts; an official skill or a 5KB plain-Markdown skill you have read yourself remains safe and useful.
- No need to reinstall everything, but "I use a Mac" is not a shield: dxgibudget.exe targets Windows, while the AI-Hulud worm and secret leaks are fully cross-platform.
- Another scanner plugin is not the answer; the cheapest reliable defence is whitelisted sources plus least privilege.
- Conclusion: AI coding tools are not the problem; handing your machine's highest execution rights to an unknown hot list is.

Slide 8, a four-tier trust matrix for third-party Skills:
- T0, in-house: hand-written by you or your team, in a private Git repo with code review; first choice, fully controlled and versioned.
- T1, official: straight from model vendors' or major companies' official repos (official CLI skills, Jane Street plain text); use freely, glance at git diff before updating.
- T2, open methodology: plain-Markdown methods published by known engineers (no binaries, no external script links); read all of it, pick only 3–5, copy into your own repo and pin the version.
- T3, blacklist: unknown aggregator "hot / rising" lists, free static sites (surge.sh), bulk -kit repos; never install, whether it shows a million or a hundred million installs.
- Best practice: do not let agents pull the latest skills from the public internet each time; pick the 5–8 plain-text skills you really use daily, review them, and copy them into your private dotfiles or control repo synced to Claude Code / Codex / Cursor.

Slide 9, six-point checklist: scan local skill folders for surge.sh or external download scripts (skills.sh poisoning); on Windows check %LOCALAPPDATA% for dxgibudget.exe (browser/wallet theft); check whether .claude/settings.local.json ever entered Git history ("don't ask again" secret leak); add local config to .gitignore and .dockerignore (secrets in public repos and Docker images); check .claude/, .cursor/rules/ and .vscode/ before opening an unfamiliar repo (AI-Hulud); install only T0/T1 or hand-reviewed plain-text skills (cuts the supply-chain attack at the source). Sources listed: JFrog Security Research, LeaderboardCoup (2026-12-21); AIR Research Lab, AI-Hulud supply-chain worm report (2026-12); Apiiro & GitGuardian, .claude/settings.local.json secret-leak audit.

# Agent reverse-engineering toolchain: REA, reverse-skill and PentAGI (for learning, interoperability and authorised testing)

> Sources: morluto/rea, zhaoxuya520/reverse-skill and vxcontrol/pentagi GitHub READMEs, collected 2026-12-24; 冰河技术 (WeChat), "GitHub可复制任意软件的三个神级开源SKILL", 2026-10-26
> Raw: [rea-reverse-skill-pentagi-readme-excerpts](../../raw/ai-coding-agents/rea-reverse-skill-pentagi-readme-excerpts.md); [2026-10-26-three-reverse-engineering-skills-rea-reverse-skill-pentagi](../../raw/ai-coding-agents/2026-10-26-three-reverse-engineering-skills-rea-reverse-skill-pentagi.md)
> Updated: 2026-12-25

## Overview

A WeChat post pitched three open-source projects as skills that can copy any software. It also tempers the hype: chained together, they can show **how** a piece of software works, but only for **self-study or compatibility work**, and never on software whose terms forbid reverse engineering. All three projects say the same in their own disclaimers.

| Tool | What it is | Stars at collection | Licence |
|---|---|---|---|
| **[REA](https://github.com/morluto/rea)** ("Reverse Engineer Anything") | MCP server + CLI that lets a coding agent inspect a built app, game or site and **return evidence** | 509688 | MIT |
| **[reverse-skill](https://github.com/zhaoxuya520/reverse-skill)** | a skill *router* that sends an agent to the right methodology and tools for APKs, binaries, JS encryption, CTFs or pentests | 46762 | MIT |
| **[PentAGI](https://github.com/vxcontrol/pentagi)** | a self-hosted multi-agent system for **authorised** penetration testing | 36851 | MIT |

## What each does

- **REA** connects an agent to local analysis tools:
  - decompilers (Hopper, Ghidra or IDA, which you must license yourself);
  - JavaScript and Electron, .NET and Android analysers;
  - firmware tools;
  - recorded network activity;
  - runtime inspection with Frida, GDB or Rizin.

  The key design choice: every answer comes with **evidence** (functions, module links, requests) and **the limits of what was examined**. Its showcases rebuild a dinosaur game's speed-up rule with a slider, and verify a rebuilt DX-Ball sound-panning routine against the original in 3,205 cases. Install with `npx rea-agents setup`.
- **reverse-skill** routes a task through rules and a scope step before anything touches a target. The scope step records authorisation and network profile, and nothing acts on the target until it's ready. Then it picks a scenario playbook and tools (jadx, apktool, Frida, IDA, Burp) and writes an Evidence → Finding → Path report. Its README reports 44 routing rules and a 221-case regression benchmark.
- **PentAGI** lets you describe a target in plain language. Specialised agents then plan and run 20+ security tools (nmap, Metasploit, sqlmap) in sandboxed Docker and produce a vulnerability report. It runs on your own servers with cloud or local models, and the README limits it to authorised testing only.

## The workflow the post suggests

1. **Start small,** not with a large project.
2. **Pick a route** with reverse-skill.
3. **Investigate** with REA, and **require evidence for every conclusion**.
4. **Write a plain-language spec** from the findings: the behaviour, formulas and thresholds, not the code.
5. **Have the agent build your own version** from that spec.
6. **Test your own build** for vulnerabilities, for example with PentAGI against your own deployment.

The post's practice example is a casual "press to jump" mini-game. The point it makes is general: if the agent guesses, the feel is wrong. You need the actual mapping from press time to jump distance and the landing thresholds, then a rebuild compared item by item. Studying a mechanic this way is how designers learn. Shipping a copy of someone else's game, its name or its assets is a different thing, and the wiki doesn't recommend it.

## Use it responsibly

- **Only analyse what you own or are authorised to examine,** or what the law allows for interoperability, research or preservation. REA, reverse-skill and PentAGI each state this, and the post adds: avoid anything whose licence explicitly forbids reverse engineering.
- **Rebuild from a behaviour spec, not from decompiled code.** Writing down *what* a feature does and re-implementing it from that is the safer and more instructive path. Copying code, art or names is not.
- **Pentest only your own systems,** or ones you have written permission to test.
- **Commercial decompilers need their own licences;** REA grants none.

## Where it fits in this wiki

- **[Testing AI agents: 15 eval techniques](agent-eval-techniques.md):** REA's rule of citing evidence and stating what remains unknown is outcome verification applied to analysis. The rebuild-then-compare loop is a regression eval.
- **[Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md):** security skills run powerful tools, so install them only from their official sources, which REA itself stresses.
- **[3d-builder](../ai-3d-and-motion/3d-builder.md):** the same research-before-building discipline, applied to 3D assets and their licences.

## See Also

- [Testing AI agents: 15 eval techniques](agent-eval-techniques.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)
- [CatBox](catbox.md)
- [Agent Reach](agent-reach.md): read-only CLI so coding agents can read Xiaohongshu, Bilibili, YouTube, Reddit and more, with fallback chains

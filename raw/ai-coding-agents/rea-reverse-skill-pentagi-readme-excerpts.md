# REA, reverse-skill and PentAGI: README excerpts

> Source: https://github.com/morluto/rea ; https://github.com/zhaoxuya520/reverse-skill ; https://github.com/vxcontrol/pentagi (README.md files via raw.githubusercontent.com)
> Collected: 2026-12-24
> Published: repositories created 2026-04-14 (rea), 2026-05-13 (reverse-skill), 2025-01-06 (pentagi)

> **Note:** All three are MIT, but only excerpts are kept here: the READMEs are long and include community links, sponsor tables and promotional sections, which are dropped. GitHub search metadata at collection: morluto/rea 509688 stars; zhaoxuya520/reverse-skill 46762 stars; vxcontrol/pentagi 36851 stars. rea-agents npm package version 7.1.0.

## REA (morluto/rea): "Reverse Engineer Anything"

- Tagline: "See a feature you like. Understand how it works, down to the binary level." Ask your coding agent about an app, a game or a website; REA lets it look inside, explain how a feature works, show the evidence, and build a version for your project.
- REA lets a coding agent inspect software locally when you have the built artifact or a recording; it returns evidence such as functions, module relationships or network requests, along with the limits of what it examined. Used through MCP or as a CLI.
- Setup: with Node.js, run npx rea-agents setup from a trusted folder outside the project to analyse; it backs up existing configuration first. Native analysis can use Hopper, Ghidra, IDA or Kuna; setup can install Hopper after asking.
- Showcases: Dinosaur game (find the rule that speeds the game up, rebuild it with a speed slider); Notion (trace a copy to the clipboard); Aegis authenticator (rebuild its six-digit login-code calculation); DX-Ball (recover sound panning, check rebuilt C against the original in 3,205 cases); a CTF flag checker; TH04 (recover a DOS game's bullet rings).
- How it works: give the agent a specific target and question; ask it to cite the observations it used and call out what remains unknown; each CLI invocation runs one command and saves Evidence for later commands.
- Targets: native binaries, JavaScript and Electron apps, websites, .NET assemblies, Android apps, firmware, recorded runtime and network activity; runtime inspection with Frida, GDB or Rizin.
- Also: practice environments for agents built from recorded web sessions or Linux desktop apps.
- Disclaimer: REA is for lawful research, education, interoperability, software preservation, and analysis of software you own or are authorized to examine. You must legally obtain and be authorized to use commercial tools (IDA Pro / Hex-Rays, Hopper, JEB); REA grants no tool licence.

## reverse-skill (zhaoxuya520/reverse-skill)

- "Cybersecurity Skills Router · 逆向技能路由包": when an AI agent (Claude Code, Codex, Cursor, OpenCode or similar) meets an APK, a binary, frontend JS encryption, a CTF challenge or a pentesting target, the package routes it to the right methodology, checks available tools and runs them.
- Flow: User task → RULES.md → MASTER-ROUTING → case-init / scope.md (auth + network_profile; no target ACT until ready) → scenario skill → tools / MCP / scripts → timeline + Evidence→Finding→Path → report + field-journal.
- Why: agents don't know whether to use jadx, apktool, Frida, IDA or BurpSuite; APK, ELF, JS, PCAP and CTF tasks need different playbooks; tools are scattered; mistakes repeat because experience isn't reused.
- Status table: 44 routing rules (R0–R45), 221-case regression benchmark, 45 tracked modules, CI on Windows + Ubuntu.
- Disclaimer: intended solely for lawful security research, education, CTF competitions, and testing of systems that you own or have explicit authorization to assess; unauthorized access, scanning, exploitation or data acquisition is strictly prohibited.

## PentAGI (vxcontrol/pentagi)

- Open-source, self-hosted multi-agent system for autonomous penetration testing; you describe a target and goal in plain language and specialised agents plan the work and run 20+ professional tools such as nmap, Metasploit and sqlmap in sandboxed Docker.
- For security engineers, penetration testers, researchers and red teams, for authorized testing only. Runs on your own servers with 10+ cloud LLM providers or local models via Ollama or vLLM; results kept in PostgreSQL with pgvector; optional Graphiti/Neo4j knowledge graph; Grafana/Prometheus monitoring; REST and GraphQL APIs; vulnerability reports.
- Developed by VXControl, a security engineering company based in Dubai. Installer for Linux, macOS and Windows via Docker Compose.

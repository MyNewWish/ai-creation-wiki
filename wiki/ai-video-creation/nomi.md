# Nomi (aqm857886159/Nomi)

> Sources: aqm857886159, Nomi GitHub README and repository metadata, collected 2026-12-10
> Raw: [nomi-readme](../../raw/ai-video-creation/nomi-readme.md)
> Updated: 2026-12-10

## Overview

Nomi (aqm857886159/Nomi, TypeScript, Electron + React) is an open-source, **local-first** desktop AI video studio for macOS (Apple Silicon and Intel) and Windows. Its built-in agent:
- splits a story into shots
- generates keyframes, then video
- lays the clips on a real timeline you can edit and export as MP4

Nomi is free, and you connect your own models and pay providers directly, with no account, subscription or markup. It is unrelated to the nomi.ai companion chatbot. As of collection: 688 stars; created 2026-05-04.

## Key features

- **Agent modes.**
  - "Ask first" (the default): anything that generates or can't be undone waits for your confirmation.
  - "Auto-run": generation starts right away, but the agent stops if a shot keeps failing or drifts outside the plan.
- **Storyboard.** One row per shot (prompt, first frame, model, duration). Locked reference cards keep a character's face consistent across shots.
- **3D director.** Pose characters and place cameras, using your phone as the viewfinder.
- **Per-shot models.** Seedance, Kling, Wan, Hailuo, Nano Banana, GPT Image and more, through APIMart, Kie.ai, Volcengine, ModelScope, a Dreamina membership, any OpenAI-compatible relay, or local ComfyUI.
- **"Let AI connect it for me".** Claude Code or Codex looks up a new model's endpoint and parameters and wires it in. You paste the key into Nomi's own page, so the assistant never sees it.
- **MCP server with 24 tools,** so Claude Code, Codex or Cursor can generate, arrange and edit, reusing the credits that come with your agent subscription.
- **Local projects.** A project is a plain folder on disk. Usage statistics are opt-in.
- Skills use a "Skill Pack v2" format.

## Licence

AGPL-3.0-only since 2026-08-01. Releases up to v0.18.1 were Apache-2.0 and keep that licence. Paid services are AGPL-compliant custom development, and there is no closed-source distribution.

## Notes

- The macOS build is not Apple Developer ID signed or notarized, so macOS may block it on first launch. Release targets are macOS arm64/x64 and Windows x64 only (no Linux).
- Sponsor links (RunningHub, Gway, APIMart) carry referral codes, which the README discloses.

## See Also

- [AI video creation tools compared](ai-video-creation-tools-compared.md)
- [IV Studio](iv-studio.md)

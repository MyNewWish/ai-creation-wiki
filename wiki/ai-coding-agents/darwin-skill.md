# darwin-skill: evolve your agent skills by blind-testing real outputs (keep, or roll back)

> Sources: alchaincyf (花叔 Huashu), darwin-skill GitHub README (v3.1) and repository metadata, collected 2026-12-31
> Raw: [darwin-skill-readme](../../raw/ai-coding-agents/darwin-skill-readme.md)
> Updated: 2027-01-01

## Overview

**darwin-skill** (alchaincyf/darwin-skill, MIT, 7541 stars at collection) is an agent skill that **improves your other skills**. It's modelled on Karpathy's autoresearch. Each round it evaluates a skill, edits it, tests it, then keeps the edit or rolls it back, like a ratchet that only turns forward. It's by Huashu, who also made [huashu-art-motion](../ai-video-creation/huashu-art-motion.md) and the Nuwa skill creator.

**The key idea (v3.0+): judge a skill by what an agent produces with it, not by how its SKILL.md reads.** The README cites research and its own logs:
- **Reading a skill document predicts almost nothing.** NVIDIA found scores from reading a skill essentially uncorrelated with the lift it gives a live agent.
- **Compact beats comprehensive.** In SkillsBench, compact skills added +19 points and comprehensive ones +0.7, and model-written skills did worse than no skill.
- **Judges can approve harmful edits.** One edit judges approved 3–0 cost 33 extra tool calls on a real device.

## How a run works

1. **Health check (zero tokens).** `darwin.py check` scans all your skills for routing problems, overly long bodies, missing references, secrets and personal paths.
2. **Test set.** Four tests by default, split half "dev" and half "held-out", using real past requests where possible.
3. **Baseline.** An agent with the skill and a bare model both run the tests. If the bare model already does the job, darwin says so. If the skill makes things worse, it **deletes before it adds**.
4. **Evolve.** Edits backed by evidence are bundled, applied in a fixed order (delete, rewrite, move, then add), and run for real. **Two blind judges** compare old and new outputs, seeing them in opposite A/B order. One round by default, two at most.
5. **Held-out check.** The original is compared with the last kept version on the held-out tests, which the edits never saw. You review the diff.
6. **Report.** Each conclusion is tagged with an evidence level, from E0 (health check) to E3 (real environment), with what was and wasn't verified and the remaining risk.

**Script rules, not the agent's judgement, decide keep or revert.**
- **Keep** an edit only if it wins more tests than it loses.
- **On a tie,** keep it only if more checks pass, or if checks are equal and the skill gets shorter.
- **"Slightly better" doesn't count.** A test is a tie when both judges call their preference slight.
- **Revert** if any check regresses.
- **Facts outrank votes.** A checkable factual objection from a judge is verified first.

## Cost and results

| You say | What it does | Cost (2 dev + 2 held-out tests) |
|---|---|---|
| health-check all my skills | ranked table from the script | about zero |
| evaluate skill X | real runs against the bare model, plus a 9-dimension score; no edits | 6 subagents |
| optimize skill X | the full cycle | 16 subagents for one round, 20 for two |
| retest X | reruns the saved tests after a model upgrade | same as evaluate |

- **v3.1 is faster.** On a planted-defect test skill, 3.1 took **6m 58s and 18 subagents**, against 14m 30s and 27 for 3.0.3. It fixed both planted defects and shrank SKILL.md from 1,475 to 1,034 bytes.
- **It works with cheaper models.** With DeepSeek models, 3.1 finished in 5m 35s.
- **A real run:** on Huashu's huashu-excel skill, darwin moved 253 lines of rarely used report detail out to references. The skill got 31% smaller and won or tied its tests.
- **The author's caveats:** one target skill, one run per version, and the 3.1 timings come from release candidates.

## Using it

- **Install:** `npx skills add alchaincyf/darwin-skill`. Install it only from `alchaincyf/darwin-skill`; the author says copies under other accounts aren't theirs. Then tell your agent, for example, "optimize skill X".
- **Before you start,** run it inside a git repo and commit your own edits first. Outside git it uses snapshots for rollback.
- **Subagents:** it needs independent ones. Without a subagent tool, it starts separate CLI processes or hands you prompts to paste into new chats.
- **Outward actions:** tests never publish, push or send messages; any test that would is listed as not verified. **Read the diff** whenever a kept edit touches shell commands, git, credentials or publishing.

**Limits:**
- A handful of tests only catches big differences, so small gains come out as ties and are reverted.
- The judges are still LLMs.
- The trigger test only simulates how each tool loads skills.

**How it relates to Anthropic's skill-creator:** skill-creator creates skills and has optional blind comparison. darwin makes blind comparison mandatory and adds held-out tests, a rule that ties go to the shorter version, and retests after a model upgrade. The README frames the two as complementary: create with one, evolve with the other.

## For creators

If you keep a library of video, game or design skills ([Seven video AI skills](../ai-video-creation/seven-video-ai-skills.md), [Awesome gamedev agent skills](../ai-game-creation/awesome-gamedev-agent-skills.md)), run the free health check across the whole folder first. Then spend subagent budget only on the skills you use most. The **compact-beats-comprehensive** finding is a good reason to trim long skills before adding to them.

## See Also

- [Testing AI agents: 15 eval techniques](agent-eval-techniques.md)
- [Agent-skill supply-chain attacks](agent-skill-supply-chain-attacks.md)
- [huashu-art-motion](../ai-video-creation/huashu-art-motion.md)
- [Seven agent skills for explainer and motion video](../ai-video-creation/seven-video-ai-skills.md)
- [Awesome gamedev agent skills](../ai-game-creation/awesome-gamedev-agent-skills.md)
- [Meng To's agent skills](../ai-game-creation/mengto-alderford-game-skills.md): a large design and game skill library; pin the commit, since it drifts without tags

# idea-forge — a Claude Code skill that hardened itself

**Live site:** https://llamaopnv.github.io/idea-forge/

`idea-forge` is an adversarial, multi-agent Claude Code skill: it hardens a single idea by
spawning rival improved versions of it, making them **debate**, and reinforcing the survivor
with the strongest objection from every round — until one battle-tested idea is left standing.

This repository is a **showcase of the skill improving itself**. We pointed idea-forge at the
one idea it knew best — its own design — and let the tournament run. The result was a
measurably stronger **v2**.

## How this artifact was produced (all autonomous)

1. **bake-to-completion** — an agent self-ran a Socratic interview + adversarial stress-test to
   flesh out the concept and write **idea-forge v1** (a single-elimination debate bracket).
2. **The meta-run** — v1's own tournament was executed with the seed idea set to *"improve the
   idea-forge skill."* 8 Opus contenders, 7 debates, judges, carry-forward reinforcement, a final
   gauntlet — **52 agent calls, ~0.9M tokens.**
3. **Synthesis** — the winning hardened design was written up as **idea-forge v2** (a
   king-of-the-hill ladder with an audited merge and a provable floor guarantee).

The only human step in the whole pipeline was granting GitHub access to publish this page.

## What changed: v1 → v2

| | v1 (before) | v2 (after) |
|---|---|---|
| Structure | Single-elimination bracket (7 debates) | King-of-the-hill ladder (running merge) |
| Seeding | Spawn order | Pre-screened best + frozen reserve |
| Reinforcement | Asserted edit | Audited graft + composable graft ledger |
| Synthesizer safety | None | Predecessor audit + rollback |
| Floor guarantee | None (can ship worse than a parent) | Audit rung: provably ≥ best original |
| Cost / run | ~24–30 Opus calls | ~18–24 (lite ~9–12) |

The single biggest win: v1 could quietly ship an idea **worse than one of its own inputs**;
v2 **cannot** — the final audit rung ships the accumulated champion only if it provably beats
the frozen best original, otherwise it ships the original.

## Repository layout

```
index.html        the showcase (before → after, the bracket, the 9 upgrades)
transcript.html   renders the full debate transcript
compare.html      v1 vs v2 SKILL.md, side by side
data/
  v1-SKILL.md, v1-run-tournament.md     idea-forge v1 (before)
  v2-SKILL.md, v2-run-tournament.md     idea-forge v2 (after)
  transcript.md                         every debate, judge score, and carry-forward edit
  idea-brief.md                         the bake-to-completion output that started it all
  changelog.json / bracket.json / gauntlet.json / contenders.json
```

## Honest limitations

- **Same-model echo chamber** — all contenders and judges share a model family; debate diversity
  is real but capped. Mixing model families is named as future work.
- **Path dependence** — a running merge is order-sensitive. v2 claims a *floor* ("no worse than the
  best original"), not a global optimum, deliberately.
- **"Better" is an LLM-judge verdict**, not an external benchmark. The next honest step is an A/B
  against a flat generate-8-pick-1 ensemble.

---

Built with [Claude Code](https://claude.com/claude-code).

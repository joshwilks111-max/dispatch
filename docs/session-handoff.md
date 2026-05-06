# Session Handoff — dispatch v0.2

**Date:** 2026-05-06  
**Model:** claude-sonnet-4-6  

## What was built

`/dispatch` v0.2 — a Claude Code plugin bridging gstack planning to superpowers execution.

### Key additions in v0.2 (vs v0.1)
- **Task granularity heuristic** — explicit 5–12 task target with split rules (≥3 files / ≥2 verifications / ≥2 concerns / explicit gate). Prevents Sonnet under-splitting observed in iter-2.
- **`<3 tasks → skip Pass 1`** rule — if the source plan is already a task list, go straight to dependency analysis.
- **Secret-leak check** — Step 1 critical review flags passwords/tokens, substitutes `<REDACTED>`, surfaces rotation reminder. Real fixture had a leaked Supabase password — caught and redacted.
- **Stripe webhook mini-example** — concrete illustration of the target task shape.
- **Model-agnostic** — removed Opus requirement paragraph. Sonnet is the default (matched Opus at 100% with 40% fewer tokens).

## Benchmark results

3 iterations total:
- Iter 1: Opus + v0.1 — with_skill 100%, baseline 54% (10 agents, both conditions)
- Iter 2: Sonnet + v0.1 — 100%, 40% fewer tokens than Opus
- Iter 3: Sonnet + v0.2 — 100%, qualitative improvements confirmed (secret check, granularity heuristic)

Full results: `dispatch-workspace/iteration-*/benchmark.md`

## Installation

Registered globally as `dispatch@local`:
- `~/.claude/plugins/installed_plugins.json` — installPath points to `~/projects/dispatch/` (source, no copy/symlink needed)
- `~/.claude/settings.json` — `"dispatch@local": true` in enabledPlugins
- `~/.claude/CLAUDE.md` — dispatch section added at top

Restart Claude Code to activate.

## Files changed this session

| File | Change |
|------|--------|
| `skills/dispatch/SKILL.md` | v0.1 → v0.2 (granularity heuristic, secret check, mini-example, model-agnostic) |
| `.claude-plugin/plugin.json` | version 0.1.0 → 0.2.0 |
| `skills/dispatch/evals/evals.json` | 5 eval cases finalised |
| `skills/dispatch/evals/fixtures/sample-gstack-plan.md` | Real gbrain plan (password redacted to `<REDACTED-ROTATE-ME>`) |
| `skills/dispatch/evals/fixtures/sample-independent-plan.md` | Synthetic: 3 notification providers, zero file overlap |
| `skills/dispatch/evals/fixtures/sample-sequential-plan.md` | Synthetic: Prisma schema migration, shared files + ordering |
| `dispatch-workspace/iteration-{1,2,3}/` | Benchmark outputs, grading, timing |

## Pending

- **Rotate Supabase password** — the original plan at `~/.claude/plans/gbrain-github-projects-and-full-operationalization.md` still has the cleartext password. Rotate it.
- **v0.3** — multi-round dispatch (SDD → parallel → SDD interleaving). Observed in eval-5 iter-3 but not yet formalised in SKILL.md.

## How to update the skill

Edit `skills/dispatch/SKILL.md` directly — installPath points at source so changes are live immediately. Bump `version` in both `.claude-plugin/plugin.json` and the `dispatch@local` entry in `~/.claude/plugins/installed_plugins.json`.

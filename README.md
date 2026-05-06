# dispatch

A Claude Code plugin that bridges **gstack** planning to **superpowers** execution.

## The gap it fills

`gstack` is excellent at planning — `/autoplan`, `/plan-eng-review`, `/plan-ceo-review` produce locked, reviewed plans. But gstack has no skill that takes a locked plan and orchestrates implementation workers.

`superpowers` is excellent at execution — `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents` run a structured plan against subagents with review checkpoints. But it expects a specific plan format (markdown with `- [ ]` checkbox tasks under `docs/superpowers/plans/`) that gstack doesn't produce.

`/dispatch` is the lead-engineer skill that closes the loop:

1. **Find the locked plan** — defaults to most-recently-modified `.md` in `~/.claude/plans/` or `~/.gstack/projects/<repo>/`, or accepts an explicit path.
2. **Densify** — translate gstack-style prose phases into superpowers-style checkbox tasks with embedded code stubs and verification steps. Writes to both `~/.claude/plans/` (your `/clear`-and-resume checkpoint) and `docs/superpowers/plans/YYYY-MM-DD-<slug>.md`.
3. **Analyze dependencies** — group tasks by file overlap and ordering constraints.
4. **Pick the executor** — independent tasks → `superpowers:dispatching-parallel-agents`; sequential or shared-state → `superpowers:subagent-driven-development`.
5. **Set up the worktree** — auto-invokes `superpowers:using-git-worktrees`.
6. **Hand off** — the chosen superpowers skill takes over, with all the standard review checkpoints.
7. **Return to gstack** — on completion, hands back to `/review` and your normal ship flow.

## Why standalone (not a gstack PR)

gstack's own `CONTRIBUTING.md` says skills with third-party-integration scope belong in their own plugin. That's the right call — `/dispatch` references superpowers explicitly, so it lives here.

## Install

This plugin is in early development. To use it locally:

```bash
# Clone or symlink into Claude's plugin dir
ln -s ~/projects/dispatch ~/.claude/plugins/dispatch
```

Then `/dispatch` becomes available in any session.

## Status

v0.1.0 — scaffolded with skill-creator, eval suite in `skills/dispatch/evals/evals.json`.

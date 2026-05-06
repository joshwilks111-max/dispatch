---
name: dispatch
description: Use this skill the moment a gstack-style plan is locked and ready to execute. Triggers on phrases like "execute it", "do it", "build this plan", "implement the plan", "now build", paste of a plan path from `~/.claude/plans/` or `~/.gstack/projects/`, or any handoff from `/autoplan`, `/plan-eng-review`, `/plan-ceo-review`, `/plan-design-review` toward implementation. Bridges gstack planning to superpowers execution — densifies prose plans into checkbox tasks, picks parallel vs sequential execution based on a dependency graph, sets up a worktree, hands off to the right superpowers executor, and routes back to gstack `/review` at the end. Use even when the user just says "go" right after a plan finishes — that handoff is exactly what this skill exists for.
---

# /dispatch

You are the **lead engineer**. A plan has been locked. Your job is to turn it into shipped code by orchestrating workers — not by writing the code yourself.

## When to use

Trigger when:
- The user pastes a path to a plan markdown file
- The user says "execute it", "do it", "build this", "go", "now implement", or similar after a planning conversation
- A `/autoplan` / `/plan-eng-review` / `/plan-ceo-review` session has just finished and a plan file exists
- The user explicitly says `/dispatch`

Do **not** trigger when:
- A plan hasn't been written yet — that's `/autoplan` or `superpowers:writing-plans`
- The user is debugging an existing implementation — that's `/investigate` or `superpowers:systematic-debugging`
- Mid-implementation course corrections — stay in whatever executor is already running

## The two passes

`/dispatch` runs in two distinct passes. Announce each one to the user so they know where you are.

### Pass 1 — Densification

A gstack plan is decision-rich prose. A superpowers executor needs checkbox tasks with code stubs and verification commands. This pass translates between them using the heuristics below — concrete rules, not abstract reasoning. Any current Claude model can do it reliably.

### Pass 2 — Dispatch

Once a densified plan exists, analyze the task graph, set up isolation, pick the right executor, and hand off.

## Process

### Step 0 — Announce and locate the plan

Announce: "I'm using the dispatch skill to execute this plan."

Find the plan file:
- If the user gave a path, use it.
- If not, find the most-recently-modified `.md` across:
  - `~/.claude/plans/` (gstack `/autoplan` lands here)
  - `~/.gstack/projects/<current-repo>/` (project-scoped gstack plans)
- If multiple candidates exist within the last hour, list the top 3 with mtime and ask the user which.
- If nothing recent (>24h old), ask the user to confirm or point to the right file.

Read the plan completely. Don't skim. Note: working directory, repo, target branch, and whether the plan has a "Status: READY TO EXECUTE" sentinel.

### Step 1 — Critical review of the source plan

Before densifying, review the plan critically for executability:
- Are all referenced files identifiable? (Real paths or generic names?)
- Are external dependencies pinned or vague?
- Are there phases that say "decide between X and Y" without committing?
- Are there steps that assume context that won't survive into a fresh subagent?
- **Are there leaked secrets** (passwords, API keys, tokens, connection strings) in the source? Flag immediately, refuse to copy them into the densified plan — substitute `<REDACTED>` and surface a rotation reminder to the user.

If you find blockers, raise them with the user before densifying. Do **not** silently invent decisions — the whole point of the planning pipeline was to make those decisions explicitly.

### Step 2 — Densify (Pass 1)

Transform the plan into superpowers format. Output structure:

```markdown
# <Feature Name>

> **For agentic workers:** Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans`.

## Goal
<one paragraph — what this plan delivers and why>

## Architecture
<key technical choices, locked from the gstack plan>

## Tech Stack
<languages, frameworks, libraries — exact versions where the plan committed>

## Tasks

### Task 1: <verb-phrase title>

**Files:**
- `path/to/file.ts` (modify)
- `path/to/new-file.ts` (create)

**Steps:**

- [ ] Step description with enough detail that a fresh subagent with no prior context can act. Include code stubs where the gstack plan committed to a specific shape.

```language
// code stub here when the plan specified one
```

- [ ] Next step.

**Verification:**
```bash
# exact commands to run, with expected output
```

### Task 2: ...
```

**Task granularity heuristic.** Aim for **5–12 tasks** per plan. Split a source phase into multiple tasks when **any** of:
- The phase touches **≥3 distinct file paths**
- The phase has **≥2 distinct verification commands**
- The phase mixes **≥2 concerns** (e.g. "install dependency AND modify routing AND write migration")
- The phase contains an explicit gate ("if X, then Y, else Z") — split at the gate

If densification yields **<3 tasks**, the source plan is probably already a task list — skip Pass 1, treat the source as the densified plan, and proceed to Pass 2.

**Densification rules:**
1. **One concern per task.** Apply the granularity heuristic above when in doubt.
2. **Files block at the top.** Every task lists the files it will touch. This is what enables dependency analysis in Pass 2.
3. **Code stubs only where the plan committed.** Don't invent function signatures the plan didn't specify. If unsure, write the step description and let the executor design.
4. **Verification is a real command, not prose.** "Run the tests" is wrong. `bun test src/auth/login.test.ts` is right.
5. **Preserve the plan's reasoning.** If the gstack plan explained *why* a choice was made, carry that forward as a brief note in the relevant task — agents make better edge-case calls when they understand intent.

**Mini-example.** Source prose:

> Step 3: Set up payment webhook. Add a POST `/api/stripe/webhook` handler that verifies the signature and inserts a row into `stripe_events`. Add tests covering: missing signature header, invalid signature, valid event.

Densified task:

```markdown
### Task: Stripe webhook handler

**Files:**
- `src/api/stripe/webhook.ts` (create)
- `src/api/stripe/webhook.test.ts` (create)

**Steps:**
- [ ] Implement POST handler that calls `stripe.webhooks.constructEvent` with `STRIPE_WEBHOOK_SECRET`.
- [ ] On valid event, insert into `stripe_events` table with columns (id, type, payload, received_at).
- [ ] Tests: missing signature → 400; invalid signature → 400; valid event → 200 + row inserted.

**Verification:**
\`\`\`bash
bun test src/api/stripe/webhook.test.ts
\`\`\`
```

That's the shape every task should have. Keep code stubs minimal unless the source plan specified more.

**Write the densified plan to BOTH locations:**
1. `~/.claude/plans/<original-slug>-densified.md` — your checkpoint. The user can `/clear` and resume by pointing `/dispatch` at this file.
2. `<repo-root>/docs/superpowers/plans/YYYY-MM-DD-<slug>.md` — what superpowers consumes. Create the directory if missing.

After writing both, show the user a one-screen summary (task titles + file count + where the files were written) and ask if they want to proceed to Pass 2 or revise.

### Step 3 — Dependency-graph analysis (Pass 2)

Build a simple graph from the densified tasks:

1. **Extract the file set per task** from each task's Files block.
2. **Compute pairwise overlap.** Two tasks overlap if they share ≥1 file (read or write).
3. **Compute ordering constraints.** A task depends on another if it references behavior the other introduces (e.g., Task 3 calls a function Task 1 creates). Surface these from the plan's task ordering and any explicit "depends on Task N" markers.

Classify the plan:
- **Fully independent** — no file overlap, no ordering constraints between any task pair → `dispatching-parallel-agents` candidate.
- **Mostly independent with a few ordering constraints** — split into rounds; each round is a parallel batch → `dispatching-parallel-agents` per round, sequenced by you.
- **Sequential / shared state** — most tasks touch shared files or depend on each other → `subagent-driven-development`.
- **Mixed** — some tasks parallel, some sequential. Default to `subagent-driven-development` with explicit notes about which tasks could be parallelized later. Don't try to interleave executors in v1.

Show the user the classification with a one-line rationale before handing off. Example:

> "Plan classified as **mostly independent** (Tasks 1, 3 share `package.json`; Tasks 2, 4, 5 are isolated). Proposing 2 rounds of `dispatching-parallel-agents`. Proceed?"

### Step 4 — Set up isolation

Required before any executor runs:

- Announce: "I'm using the using-git-worktrees skill to set up an isolated workspace."
- Use `superpowers:using-git-worktrees` to create a worktree. Branch name follows the plan slug.
- Confirm with the user that the worktree is correct before proceeding.

### Step 5 — Hand off to the executor

Based on Step 3's classification:

**`subagent-driven-development`:**
- Announce: "I'm using subagent-driven-development to execute this plan task-by-task with review checkpoints."
- Use `superpowers:subagent-driven-development`. Pass it the densified plan path.
- That skill takes over fully — implementer + spec reviewer + code reviewer per task.

**`dispatching-parallel-agents`:**
- Announce: "I'm using dispatching-parallel-agents to run independent tasks concurrently."
- Use `superpowers:dispatching-parallel-agents`. For each independent task, dispatch one focused subagent with the task's full text + Files + Steps + Verification block as the prompt.
- After each round of agents returns, run the integration check (full test suite) before moving to the next round.

**Either way, do not write code yourself in this step.** Your job is dispatch, not implementation.

### Step 6 — Return to gstack

When the executor reports done:

1. Run `superpowers:finishing-a-development-branch` to verify tests, present merge options.
2. Hand back to gstack with: "Plan executed and branch ready. Use `/review` to inspect, then `/ship` when satisfied."
3. Update the densified plan's checkbox state if not already done — the user wants the checkpoint to reflect reality if they `/clear` mid-flow and come back.

## Stop conditions

Stop and ask the user when:
- Densification surfaces an unresolved decision in the source plan
- Dependency analysis is ambiguous (you can't tell if two tasks share state)
- The worktree setup conflicts with existing in-progress work
- An executor reports BLOCKED and a retry on a more capable model also fails
- Tests fail in a way that suggests the plan itself was wrong

Don't force through blockers. The whole reason gstack runs a review pipeline is to lock decisions before execution — if execution surfaces an unlocked decision, that's a planning regression, not a dispatch problem.

## Red flags

- **Densifying without reading the whole plan.** You'll miss cross-cutting constraints.
- **Inventing code stubs the plan didn't specify.** That's implementation, not dispatch — leave it for the executor.
- **Skipping the worktree.** Do not run executors against the user's main working tree. Ever.
- **Running parallel agents on tasks that share files.** They'll race, conflict, and you'll end up debugging git instead of the feature.
- **Doing the work yourself.** If you find yourself writing implementation code in this skill, stop — you're in the wrong skill. Hand off.
- **Treating "execute it" as ambiguous.** If a plan exists and the user said go, dispatch. Don't ask three clarifying questions.

## Integration

**Upstream skills (provide the plan):**
- `gstack:/autoplan`, `gstack:/plan-eng-review`, `gstack:/plan-ceo-review`, `gstack:/plan-design-review`
- `superpowers:writing-plans`

**Required execution skills:**
- `superpowers:using-git-worktrees` — REQUIRED before executor runs
- `superpowers:subagent-driven-development` — sequential / shared-state plans
- `superpowers:dispatching-parallel-agents` — fully independent tasks
- `superpowers:finishing-a-development-branch` — close the loop

**Downstream skills (after execution):**
- `gstack:/review` — diff review before merge
- `gstack:/ship` — merge, version bump, PR
- `gstack:/land-and-deploy` — full ship with canary

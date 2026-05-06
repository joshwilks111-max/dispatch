# Plan: GitHub Projects → gbrain + Full Operationalization

**Scope decisions (from review):**
- Import 4 active repos only (PropdevNZ, MGroupFeaso, LEDGER, anzsco-worktypes)
- Federate those 4 with the default brain (agent queries work without --source flags)
- Run pilot on PropdevNZ first, validate before importing the rest

---

## Pre-conditions

- `GBRAIN_POOL_SIZE=2` required on all gbrain CLI calls (Supabase session pooler limit)
- All commands below assume this is set in env or prefixed manually
- `gh auth status` must pass (verify before bulk clone)

---

## Step 0: Fix gstack-brain source (0 pages since postgres migration)

```bash
cd ~/brain
GBRAIN_POOL_SIZE=2 gbrain sync --repo ~/brain --source gstack-brain
GBRAIN_POOL_SIZE=2 gbrain embed --stale
```

Expected: gstack-brain goes from 0 to ~N pages. Check with `gbrain sources list`.

---

## Step 1: Pre-import health check

```bash
GBRAIN_POOL_SIZE=2 gbrain doctor --json
GBRAIN_POOL_SIZE=2 gbrain stats
```

Note current pages, chunks, and embedding % before adding new sources.

---

## Step 2: Clone and import PropdevNZ (pilot — validate first)

```bash
mkdir -p ~/repos
gh repo clone joshwilks111-max/PropdevNZ ~/repos/PropdevNZ

# Register as gbrain source, FEDERATED (joins default brain search)
GBRAIN_POOL_SIZE=2 gbrain sources add propdevnz \
  --path ~/repos/PropdevNZ \
  --name "PropdevNZ" \
  --federated

# Attach dotfile so gbrain auto-resolves inside this dir
cd ~/repos/PropdevNZ
GBRAIN_POOL_SIZE=2 gbrain sources attach propdevnz

# Import code with semantic chunking (--no-embed for large repos, embed after)
GBRAIN_POOL_SIZE=2 gbrain import ~/repos/PropdevNZ --source propdevnz --no-embed

# Embed after import
GBRAIN_POOL_SIZE=2 gbrain embed --stale

# Extract knowledge graph
GBRAIN_POOL_SIZE=2 gbrain extract links --source propdevnz
GBRAIN_POOL_SIZE=2 gbrain extract timeline --source propdevnz
```

### Pilot validation — run these 3 queries. If they return useful results, proceed:

```bash
GBRAIN_POOL_SIZE=2 gbrain query "how are property listings structured in PropdevNZ?"
GBRAIN_POOL_SIZE=2 gbrain query "what database schema does PropdevNZ use?"
GBRAIN_POOL_SIZE=2 gbrain query "how does authentication work in PropdevNZ?"
```

If queries return file paths, type signatures, and context — the import worked.
If queries return nothing useful — check chunk count: `gbrain sources list`, then `gbrain stats --source propdevnz`.

---

## Step 3: Import remaining 3 active repos (after pilot validates)

### MGroupFeaso

```bash
gh repo clone joshwilks111-max/MGroupFeaso ~/repos/MGroupFeaso

GBRAIN_POOL_SIZE=2 gbrain sources add mgroupfeaso \
  --path ~/repos/MGroupFeaso \
  --name "MGroupFeaso" \
  --federated

cd ~/repos/MGroupFeaso && GBRAIN_POOL_SIZE=2 gbrain sources attach mgroupfeaso

GBRAIN_POOL_SIZE=2 gbrain import ~/repos/MGroupFeaso --source mgroupfeaso --no-embed
GBRAIN_POOL_SIZE=2 gbrain embed --stale
GBRAIN_POOL_SIZE=2 gbrain extract links --source mgroupfeaso
GBRAIN_POOL_SIZE=2 gbrain extract timeline --source mgroupfeaso
```

### LEDGER

```bash
gh repo clone joshwilks111-max/LEDGER ~/repos/LEDGER

GBRAIN_POOL_SIZE=2 gbrain sources add ledger \
  --path ~/repos/LEDGER \
  --name "LEDGER" \
  --federated

cd ~/repos/LEDGER && GBRAIN_POOL_SIZE=2 gbrain sources attach ledger

GBRAIN_POOL_SIZE=2 gbrain import ~/repos/LEDGER --source ledger --no-embed
GBRAIN_POOL_SIZE=2 gbrain embed --stale
GBRAIN_POOL_SIZE=2 gbrain extract links --source ledger
GBRAIN_POOL_SIZE=2 gbrain extract timeline --source ledger
```

### anzsco-worktypes

```bash
gh repo clone joshwilks111-max/anzsco-worktypes ~/repos/anzsco-worktypes

GBRAIN_POOL_SIZE=2 gbrain sources add anzsco \
  --path ~/repos/anzsco-worktypes \
  --name "anzsco-worktypes" \
  --federated

cd ~/repos/anzsco-worktypes && GBRAIN_POOL_SIZE=2 gbrain sources attach anzsco

GBRAIN_POOL_SIZE=2 gbrain import ~/repos/anzsco-worktypes --source anzsco --no-embed
GBRAIN_POOL_SIZE=2 gbrain embed --stale
GBRAIN_POOL_SIZE=2 gbrain extract links --source anzsco
GBRAIN_POOL_SIZE=2 gbrain extract timeline --source anzsco
```

---

## Step 4: Fix graph coverage on default source

The default source (brain repo) has 21% links, 17% timeline. Run extraction to backfill:

```bash
GBRAIN_POOL_SIZE=2 gbrain extract links --source db
GBRAIN_POOL_SIZE=2 gbrain extract timeline --source db
```

These scan pages for wiki-link patterns and timeline entries. Should improve graph coverage.

---

## Step 5: Full operationalization

### 5a. Skillpack install

```bash
GBRAIN_POOL_SIZE=2 gbrain skillpack install --all
```

Installs 25 curated skills (brain-ops, signal-detector, meeting-ingestion, etc.) into your
OpenClaw workspace (AGENTS.md / RESOLVER.md). Run from your alphaclaw repo.

### 5b. Autopilot setup (self-maintaining brain daemon)

```bash
GBRAIN_POOL_SIZE=2 gbrain autopilot --install
```

Sets up sync + extract + embed on a cron schedule. Brain stays current without manual runs.

### 5c. Live sync cron for brain repo

The brain repo (~/brain) needs a recurring sync so new pages surface in queries. Options:

**Option A: OpenClaw cron job** (if OpenClaw is running)
```
Name: gbrain-brain-sync
Schedule: */15 * * * *
Prompt: Run: GBRAIN_POOL_SIZE=2 gbrain sync --repo ~/brain && GBRAIN_POOL_SIZE=2 gbrain embed --stale
```

**Option B: Windows Task Scheduler** (always-on)
```powershell
$action = New-ScheduledTaskAction -Execute "bash" -Argument "-c 'GBRAIN_POOL_SIZE=2 gbrain sync --repo ~/brain && GBRAIN_POOL_SIZE=2 gbrain embed --stale'"
$trigger = New-ScheduledTaskTrigger -RepetitionInterval (New-TimeSpan -Minutes 15) -Once -At (Get-Date)
Register-ScheduledTask -Action $action -Trigger $trigger -TaskName "gbrain-brain-sync" -RunLevel Highest
```

### 5d. Dream cycle (session synthesis)

Synthesizes Claude Code session transcripts into brain pages. Requires `dream.synthesize.session_corpus_dir`.

Add to `~/.gbrain/config.json`:
```json
{
  "engine": "postgres",
  "database_url": "...(existing)...",
  "dream": {
    "synthesize": {
      "session_corpus_dir": "C:/Users/joshw/.claude/projects/C--Users-joshw/",
      "verdict_model": "claude-haiku-4-5-20251001"
    },
    "patterns": {
      "lookback_days": 30,
      "min_evidence": 3
    }
  }
}
```

Test dry-run first:
```bash
GBRAIN_POOL_SIZE=2 gbrain dream --dry-run --dir ~/brain --phase synthesize
```

If that passes, add to autopilot cron:
```bash
GBRAIN_POOL_SIZE=2 gbrain dream --dir ~/brain
```

### 5e. Integrations (optional, after core is working)

```bash
GBRAIN_POOL_SIZE=2 gbrain integrations show credential-gateway   # Step 1: OAuth setup
GBRAIN_POOL_SIZE=2 gbrain integrations show calendar-to-brain    # Calendar events → brain pages
GBRAIN_POOL_SIZE=2 gbrain integrations show email-to-brain       # Gmail → brain pages
```

These require credential-gateway OAuth setup first. Do after repos are indexed.

---

## Step 6: Verify

```bash
GBRAIN_POOL_SIZE=2 gbrain sources list
GBRAIN_POOL_SIZE=2 gbrain doctor --json
GBRAIN_POOL_SIZE=2 gbrain stats

# Per-repo validation queries
GBRAIN_POOL_SIZE=2 gbrain query "how does PropdevNZ handle property filtering?"
GBRAIN_POOL_SIZE=2 gbrain query "what is the Akahu auth flow in LEDGER?"
GBRAIN_POOL_SIZE=2 gbrain query "show me the database schema for MGroupFeaso feasibility calculations"
```

**Target state:**
- Sources: default (1,124+ pages, federated), gstack-brain (federated), propdevnz, mgroupfeaso, ledger, anzsco (all federated)
- graph_coverage: >40% links (up from 21%)
- brain_score: >65 (up from 48)
- embeddings: 100% across all sources
- doctor: all checks pass

---

## Open Questions / Future

- **Other 12 repos**: Can be added later with `gbrain sources add` + `gbrain import`. Same pattern.
- **alphaclaw**: Agent code — add when you want the agent to understand its own code.
- **Heidi**: Markdown templates — use `gbrain sync` not `gbrain import`.
- **Soul audit**: Run `/soul-audit` in OpenClaw. Creates SOUL.md, USER.md, ACCESS_POLICY.md.
- **Password rotation reminder**: Supabase DB password `<REDACTED-ROTATE-ME>` was shared in chat — rotate it after this session.

---

## NOT in Scope (this plan)

- Remaining 12 repos (PropDev, FarmIntel, KiwiBooks, Heidi, web-automation-revolut,
  training-coach, InsightTrainer, Sauna, Wiggly-squiggly, openclaw-workspace, alphaclaw)
- gbrain HTTP OAuth server (`gbrain serve --http`)
- Cross-source federation beyond the 4 active repos
- CI/CD integration

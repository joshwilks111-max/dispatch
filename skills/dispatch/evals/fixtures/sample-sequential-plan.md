# Drop legacy `customer_email_v1` column

> **For agentic workers:** Use `superpowers:subagent-driven-development` — these tasks are strictly sequential and share schema state.

## Goal

Remove the legacy `customer_email_v1` column from the `customers` table after migrating all reads/writes to `customer_email_v2`. Three ordered migrations, with a backfill in the middle.

## Architecture

- Prisma schema is the source of truth.
- Each migration is a separate Prisma migration directory; the backfill runs as a one-shot script between migrations.
- Order is mandatory: introduce v2 → backfill → drop v1. Reordering breaks production.
- All three tasks touch `prisma/schema.prisma` and produce migrations under `prisma/migrations/`.

## Tech Stack

- PostgreSQL 16
- Prisma 6.1.0
- Node 22, TypeScript 5.6

## Tasks

### Task 1: Add `customer_email_v2` column and dual-write

**Files:**
- `prisma/schema.prisma` (modify — add v2 column)
- `prisma/migrations/<timestamp>_add_customer_email_v2/migration.sql` (create)
- `src/customers/service.ts` (modify — dual-write to both columns)
- `src/customers/service.test.ts` (modify)

**Steps:**

- [ ] Add `customer_email_v2 TEXT` to the `customers` model in `prisma/schema.prisma`.
- [ ] Run `prisma migrate dev --name add_customer_email_v2` to generate the migration.
- [ ] Update `CustomerService.create()` and `update()` to write to both columns.
- [ ] Update tests to assert dual-write.

**Verification:**
```bash
bun test src/customers/service.test.ts
bunx prisma migrate status
```

**Depends on:** none.

### Task 2: Backfill v2 from v1 for all existing rows

**Files:**
- `scripts/backfill-customer-email-v2.ts` (create)
- `prisma/schema.prisma` (no change — relies on Task 1's column)

**Steps:**

- [ ] Write a backfill script that copies `customer_email_v1 → customer_email_v2` where `customer_email_v2 IS NULL`, in batches of 1000.
- [ ] Add a dry-run flag.
- [ ] Run against staging, verify row count matches, then run against production.

```typescript
// scripts/backfill-customer-email-v2.ts
const BATCH_SIZE = 1000;
async function backfill(dryRun: boolean) { /* ... */ }
```

**Verification:**
```bash
bun scripts/backfill-customer-email-v2.ts --dry-run
# expected: prints count of rows that would be updated
```

**Depends on:** Task 1 (column must exist before backfill).

### Task 3: Drop `customer_email_v1` column and remove dual-write

**Files:**
- `prisma/schema.prisma` (modify — remove v1 column)
- `prisma/migrations/<timestamp>_drop_customer_email_v1/migration.sql` (create)
- `src/customers/service.ts` (modify — remove dual-write, write only to v2)
- `src/customers/service.test.ts` (modify)

**Steps:**

- [ ] Remove `customer_email_v1` from the `customers` model.
- [ ] Run `prisma migrate dev --name drop_customer_email_v1`.
- [ ] Remove dual-write from `CustomerService`; write only to `customer_email_v2`.
- [ ] Update tests.

**Verification:**
```bash
bun test src/customers/service.test.ts
bunx prisma migrate status
```

**Depends on:** Task 2 (backfill must be complete in all environments before column is dropped).

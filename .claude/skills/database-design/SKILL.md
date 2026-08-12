---
name: database-design
description: Schema design, migration conventions, indexing strategy, and seed data patterns for relational and document databases. Use when designing new tables/collections, writing migrations, adding indexes, or reviewing data-layer changes. Applies to any DB engine (PostgreSQL, MySQL, SQLite, MongoDB, Firestore).
---

# Database Design

## 1. Schema Design Principles

- **Normalize by default.** Start with a normalized (3NF) relational schema. Denormalize only for a measured performance need, and leave a comment explaining why (`-- denormalized: avoids N+1 on the order list endpoint, see #123`).
- **Every table has:** a primary key (prefer a UUID or a database-generated identity/serial — pick one convention and use it everywhere in the project), `created_at`, and `updated_at` timestamps.
- **Foreign keys are explicit about delete behavior.** Never leave `ON DELETE` unspecified — choose `CASCADE`, `RESTRICT`, or `SET NULL` deliberately per relationship, and document why when it's not the obvious default (`RESTRICT` is the safe default when in doubt).
- **One column, one meaning.** Don't overload a column (e.g., a `status` column that means different things depending on a `type` column) — split into separate columns or use a proper enum/lookup table.
- **Nullable means optional, not "not decided yet."** A column should be `NOT NULL` unless the business rule genuinely allows the value to be absent.

## 2. Migration Conventions

- **One migration = one logical change.** Don't bundle unrelated schema changes into a single migration file.
- **Every migration has a rollback.** Write the `down`/rollback alongside the `up` — never ship a migration you can't reverse. If a migration is genuinely irreversible (e.g., a destructive data transform), say so explicitly in the down migration as a no-op with a comment, don't silently omit it.
- **Naming:** sequential-numbered or timestamp-based depending on the project's migration tool — match whatever the codebase already uses (`NNN_verb_description.up.sql`, `20240115120000_add_orders_table.js`, Django's auto-numbered migrations, Alembic revision IDs). Never mix conventions within one project.
- **Migrations are immutable once merged.** Never edit a migration that has already been merged/deployed — write a new migration to make the further change, even to fix a typo in the original.
- **Zero-downtime schema changes use the expand-contract pattern**, not a single big-bang change:
  1. **Expand:** Add the new column/table as nullable (or with a safe default), deploy.
  2. **Backfill:** Populate the new column for existing rows in a separate, batched migration or background job (avoid a single long-running `UPDATE` that locks the table on a large table).
  3. **Migrate reads/writes:** Deploy application code that reads/writes the new shape, while still tolerating the old shape if a rolling deploy is in play.
  4. **Contract:** Once all traffic is on the new shape, make the column `NOT NULL` / drop the old column in a final migration.
  - Renaming a column follows the same pattern: add new column → dual-write → backfill → migrate reads → drop old column. Never `ALTER COLUMN ... RENAME` directly on a live table serving traffic without this sequence, unless the team has confirmed downtime is acceptable.

## 3. Indexing

- **Index every foreign key column** — most databases do not do this automatically, and unindexed foreign keys cause slow joins and slow cascading deletes.
- **Index columns used in `WHERE`, `JOIN`, and `ORDER BY`** on any query path that runs frequently or against a large table.
- **Composite index column order matters** — put the column used for equality checks first, range/sort columns last (leftmost-prefix rule: an index on `(a, b)` serves queries filtering on `a` alone or `a AND b`, but not `b` alone).
- **Don't over-index.** Every index speeds up reads but slows down writes and costs storage — only add an index backed by an actual slow-query observation (`EXPLAIN ANALYZE`), not speculatively.
- **Verify with `EXPLAIN` before assuming an index helps** — confirm the query planner is actually using it, and that it changes the plan from a sequential/collection scan to an index scan.

## 4. Seed Data

- **Seed scripts are deterministic** — same input, same output, safe to re-run (`upsert`, not blind `insert`).
- **Never seed against production.** Seed scripts target local/dev/test databases only; production data is either migrated forward or populated through normal application flows.
- **Keep seed data separate from migrations.** Migrations change structure; seed scripts populate data. Don't put `INSERT` statements for fixture/demo data inside a schema migration.

## 5. Document / NoSQL Databases (MongoDB, Firestore, DynamoDB)

- **Design around access patterns, not entities.** Unlike relational modeling, start from "what queries will this collection need to answer" and shape the document structure to serve those queries directly.
- **Denormalization is the default here, not the exception** — embedding related data avoids joins the database doesn't support well. Embed when the related data is always read together and doesn't grow unbounded; reference (store an ID) when the related data is large, grows unbounded (e.g., comments on a post), or is shared/updated independently across many parents.
- **Watch document size limits** (e.g., MongoDB's 16MB document cap) — an unbounded embedded array (e.g., "all orders embedded in a user document") will eventually break; use a reference + separate collection for anything that grows without bound.
- **Still version your schema changes** — document databases are schema-*flexible*, not schema-*less* in practice. Track shape changes (e.g., a `schemaVersion` field, or a migration script that walks and transforms existing documents) the same way you would a relational migration.

## 6. Checklist

Before finalizing any schema change or migration:
- [ ] Table/collection has a primary key and timestamps (relational) or a clear ID + access-pattern-driven shape (document)
- [ ] Foreign key delete behavior is explicit
- [ ] Migration has a working rollback
- [ ] Large/live tables use the expand-contract pattern, not a single blocking change
- [ ] New frequent query paths (`WHERE`/`JOIN`/`ORDER BY`) are indexed, verified with `EXPLAIN`
- [ ] Seed data is deterministic and separate from migrations
- [ ] For document DBs: unbounded growth fields are referenced, not embedded

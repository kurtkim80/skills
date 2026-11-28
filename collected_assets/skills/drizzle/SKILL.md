---
name: drizzle
description: Design and maintain type-safe SQL database schemas, relations, queries, and migrations with Drizzle ORM for PostgreSQL, MySQL, or SQLite. Use when writing Drizzle table definitions, drizzle-kit migrations, transactions, or typed queries; use sql-optimization-skill for query tuning and EXPLAIN analysis, and database-migrations-skill for zero-downtime rollout planning.
---

# Drizzle ORM

Author type-safe, maintainable Drizzle ORM schemas, relational queries, and migrations aligned with the project's SQL dialect and migration pipeline.

## Inspect First

Before modifying schemas or queries, inspect:

- `drizzle.config.ts` / `drizzle.config.js` (dialect, schema path, migrations output directory, casing conventions)
- Installed `drizzle-orm` and `drizzle-kit` versions in `package.json`
- Existing schema files, shared column helpers, DB client initialization, and migration history

## Core Principles & Workflow

1. **Consistent Schema & Naming Conventions:** Match the project's column naming convention (typically `snake_case` SQL columns mapped to `camelCase` TypeScript keys, or Drizzle `casing: 'snake_case'`). Keep shared timestamp/audit columns in a reusable helper rather than repeating them across tables.
2. **Explicit Constraints, Foreign Keys & Indexes:** Declare `notNull()`, `.references(() => parent.id, { onDelete: ... })`, unique constraints, and B-tree/composite indexes directly in the table definition's third-argument callback so `drizzle-kit` tracks them cleanly.
3. **Infer Types From Schema:** Export `$inferSelect` and `$inferInsert` types (and `drizzle-zod` / `valibot` schemas if used) directly from table definitions instead of maintaining duplicate manual TypeScript interfaces.
4. **Transactions & Safe Batching:** Wrap multi-table writes in `db.transaction(async (tx) => { ... })`. Avoid N+1 loops; use `db.query.*.findMany({ with: ... })` or explicit SQL joins with projections (`select({ ... })`) to fetch only needed columns.
5. **Migration Discipline:** Generate SQL migrations via `drizzle-kit generate` and review the generated SQL before applying—especially for column renames, enum changes, or `NOT NULL` additions on populated tables.

See [schema-and-migrations.md](references/schema-and-migrations.md) for reusable column helpers, indexed table definitions, relations, and transaction examples.

## Verification Checklist

- [ ] `drizzle-kit generate` (or `check`) produces clean, expected SQL with no unintended table/column drops
- [ ] Foreign keys have explicit `onDelete` behavior and supporting indexes
- [ ] Queries select only required columns and wrap multi-step writes in `db.transaction`
- [ ] Typecheck passes using `$inferSelect` / `$inferInsert` types

## Reference

Adapted for this repository's standards with reference to official Drizzle ORM documentation and `lobehub/drizzle`.

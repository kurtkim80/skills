# Drizzle ORM Schema & Migration Patterns (PostgreSQL)

## 1. Shared Timestamp Helper & Indexed Table

```ts
import { index, pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core';

export const timestamps = {
  createdAt: timestamp('created_at', { withTimezone: true })
    .defaultNow()
    .notNull(),
  updatedAt: timestamp('updated_at', { withTimezone: true })
    .defaultNow()
    .$onUpdate(() => new Date())
    .notNull(),
};

export const users = pgTable('users', {
  id: uuid('id').defaultRandom().primaryKey(),
  email: text('email').notNull().unique(),
  ...timestamps,
});

export const documents = pgTable(
  'documents',
  {
    id: uuid('id').defaultRandom().primaryKey(),
    userId: uuid('user_id')
      .notNull()
      .references(() => users.id, { onDelete: 'cascade' }),
    title: text('title').notNull(),
    status: text('status', { enum: ['draft', 'published'] })
      .default('draft')
      .notNull(),
    ...timestamps,
  },
  (table) => [
    index('documents_user_id_idx').on(table.userId),
    index('documents_user_status_idx').on(table.userId, table.status),
  ],
);

export type Document = typeof documents.$inferSelect;
export type NewDocument = typeof documents.$inferInsert;
```

## 2. Transactions & Projections

```ts
await db.transaction(async (tx) => {
  const [doc] = await tx
    .insert(documents)
    .values({ userId, title })
    .returning({ id: documents.id, title: documents.title });

  await tx.insert(auditLogs).values({ entityId: doc.id, action: 'created' });
  return doc;
});
```

## 3. Migration Review Notes

- Prefer `drizzle-kit generate` + `drizzle-kit migrate` in production pipelines over `drizzle-kit push`.
- For adding a `NOT NULL` column to an existing populated table, split into nullable add -> backfill -> `SET NOT NULL` (see `database-migrations-skill`).

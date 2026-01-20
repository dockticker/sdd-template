---
name: Backend Models
description: Your approach to handling backend models. Use this skill when working on files where backend models comes into play.
---

# Backend Models

This Skill provides Claude Code with specific guidance for defining database schemas using **Drizzle ORM** with **PostgreSQL**.

## Quick Reference

### Schema Definition

```typescript
import { pgTable, uuid, text, timestamp, boolean, integer } from 'drizzle-orm/pg-core'

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  role: text('role').notNull().default('user'),
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull()
})
```

### Type Inference

```typescript
import { InferSelectModel, InferInsertModel } from 'drizzle-orm'

export type User = InferSelectModel<typeof users>
export type NewUser = InferInsertModel<typeof users>
```

### Relations

```typescript
import { relations } from 'drizzle-orm'

export const postsRelations = relations(posts, ({ one, many }) => ({
  author: one(users, {
    fields: [posts.authorId],
    references: [users.id]
  }),
  comments: many(comments)
}))
```

### Common Column Types

- **Primary Key**: `uuid('id').primaryKey().defaultRandom()`
- **String**: `text('name').notNull()`, `varchar('code', { length: 10 })`
- **Number**: `integer('count').default(0)`, `decimal('amount', { precision: 10, scale: 2 })`
- **Boolean**: `boolean('is_active').default(true)`
- **Timestamp**: `timestamp('created_at').defaultNow().notNull()`
- **JSON**: `jsonb('metadata').$type<{ key: string }>()`
- **Foreign Key**: `uuid('user_id').references(() => users.id)`

### Best Practices

- Use `uuid` for primary keys (not auto-increment)
- Always include `createdAt` and `updatedAt`
- Use `notNull()` explicitly for required fields
- Define foreign key constraints with `references()`
- Infer types with `InferSelectModel`/`InferInsertModel`

## Full Reference

For complete patterns, see: [backend models](../../../agent-os/standards/backend/models.md)

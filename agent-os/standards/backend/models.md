## Database Model Best Practices (Drizzle ORM + PostgreSQL)

### Core Principles

- **Type Safety**: Use Drizzle's type inference for compile-time safety
- **Schema as Code**: Define schemas in TypeScript, generate migrations
- **Clear Naming**: Singular for types, plural for tables
- **Data Integrity**: Use database constraints (NOT NULL, UNIQUE, foreign keys)
- **Timestamps**: Include created_at and updated_at on all tables

---

## Drizzle Setup

### Installation

```bash
bun add drizzle-orm postgres
bun add -d drizzle-kit
```

### Configuration

```typescript
// drizzle.config.ts
import type { Config } from 'drizzle-kit'

export default {
  schema: './src/db/schema.ts',
  out: './src/db/migrations',
  dialect: 'postgresql',
  dbCredentials: {
    url: process.env.DATABASE_URL!
  }
} satisfies Config
```

### Database Connection

```typescript
// src/db/index.ts
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'
import * as schema from './schema'

const client = postgres(process.env.DATABASE_URL!)
export const db = drizzle(client, { schema })
```

---

## Schema Definition

### Basic Table

```typescript
// src/db/schema.ts
import { pgTable, text, timestamp, uuid, boolean, integer } from 'drizzle-orm/pg-core'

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

// Infer types from schema
export type User = InferSelectModel<typeof users>
export type NewUser = InferInsertModel<typeof users>

// User = { id: string, email: string, name: string, ... }
// NewUser = { email: string, name: string, role?: string, ... }
```

### Relations

```typescript
import { pgTable, text, uuid, timestamp } from 'drizzle-orm/pg-core'
import { relations } from 'drizzle-orm'

// Tables
export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow().notNull()
})

export const posts = pgTable('posts', {
  id: uuid('id').primaryKey().defaultRandom(),
  title: text('title').notNull(),
  content: text('content'),
  authorId: uuid('author_id').notNull().references(() => users.id),
  createdAt: timestamp('created_at').defaultNow().notNull()
})

export const comments = pgTable('comments', {
  id: uuid('id').primaryKey().defaultRandom(),
  content: text('content').notNull(),
  postId: uuid('post_id').notNull().references(() => posts.id),
  authorId: uuid('author_id').notNull().references(() => users.id),
  createdAt: timestamp('created_at').defaultNow().notNull()
})

// Relations
export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
  comments: many(comments)
}))

export const postsRelations = relations(posts, ({ one, many }) => ({
  author: one(users, {
    fields: [posts.authorId],
    references: [users.id]
  }),
  comments: many(comments)
}))

export const commentsRelations = relations(comments, ({ one }) => ({
  post: one(posts, {
    fields: [comments.postId],
    references: [posts.id]
  }),
  author: one(users, {
    fields: [comments.authorId],
    references: [users.id]
  })
}))
```

---

## Common Column Types

```typescript
import {
  pgTable,
  uuid,
  text,
  varchar,
  integer,
  bigint,
  boolean,
  timestamp,
  date,
  json,
  jsonb,
  decimal,
  serial,
  pgEnum
} from 'drizzle-orm/pg-core'

// Enum
export const roleEnum = pgEnum('role', ['admin', 'user', 'guest'])

export const example = pgTable('example', {
  // Primary keys
  id: uuid('id').primaryKey().defaultRandom(),
  // or
  id: serial('id').primaryKey(),

  // Strings
  name: text('name').notNull(),
  code: varchar('code', { length: 10 }),

  // Numbers
  count: integer('count').default(0),
  amount: decimal('amount', { precision: 10, scale: 2 }),
  bigNumber: bigint('big_number', { mode: 'number' }),

  // Boolean
  isActive: boolean('is_active').default(true),

  // Dates
  createdAt: timestamp('created_at').defaultNow(),
  birthDate: date('birth_date'),

  // JSON
  metadata: json('metadata').$type<{ key: string }>(),
  settings: jsonb('settings'),

  // Enum
  role: roleEnum('role').default('user'),

  // Foreign key
  userId: uuid('user_id').references(() => users.id)
})
```

---

## Queries

### Select

```typescript
import { db } from '@/db'
import { users, posts } from '@/db/schema'
import { eq, and, or, like, desc, asc } from 'drizzle-orm'

// Basic select
const allUsers = await db.select().from(users)

// Select specific columns
const userNames = await db.select({
  id: users.id,
  name: users.name
}).from(users)

// Where clause
const activeUsers = await db
  .select()
  .from(users)
  .where(eq(users.isActive, true))

// Multiple conditions
const filtered = await db
  .select()
  .from(users)
  .where(
    and(
      eq(users.role, 'admin'),
      like(users.email, '%@company.com')
    )
  )

// Order and limit
const recent = await db
  .select()
  .from(users)
  .orderBy(desc(users.createdAt))
  .limit(10)

// With relations
const usersWithPosts = await db.query.users.findMany({
  with: {
    posts: true
  }
})
```

### Insert

```typescript
// Single insert
const [newUser] = await db
  .insert(users)
  .values({
    email: 'user@example.com',
    name: 'John Doe'
  })
  .returning()

// Multiple insert
const newUsers = await db
  .insert(users)
  .values([
    { email: 'user1@example.com', name: 'User 1' },
    { email: 'user2@example.com', name: 'User 2' }
  ])
  .returning()

// Upsert (insert or update)
await db
  .insert(users)
  .values({ email: 'user@example.com', name: 'John' })
  .onConflictDoUpdate({
    target: users.email,
    set: { name: 'John Updated' }
  })
```

### Update

```typescript
// Update with where
const [updated] = await db
  .update(users)
  .set({ name: 'New Name' })
  .where(eq(users.id, userId))
  .returning()

// Update multiple fields
await db
  .update(users)
  .set({
    name: 'New Name',
    updatedAt: new Date()
  })
  .where(eq(users.id, userId))
```

### Delete

```typescript
// Delete with where
const [deleted] = await db
  .delete(users)
  .where(eq(users.id, userId))
  .returning()

// Delete multiple
await db
  .delete(users)
  .where(eq(users.isActive, false))
```

---

## Migrations

### Generate Migration

```bash
bun drizzle-kit generate
```

### Apply Migrations

```bash
bun drizzle-kit migrate
```

### Push (Development)

```bash
bun drizzle-kit push
```

---

## File Structure

```
src/db/
├── index.ts           # Database connection
├── schema.ts          # All table definitions
├── schema/            # Or split by domain
│   ├── users.ts
│   ├── posts.ts
│   └── index.ts
└── migrations/        # Generated migrations
    ├── 0000_initial.sql
    └── 0001_add_posts.sql
```

---

## Best Practices

### Do

- Use `uuid` for primary keys (better for distributed systems)
- Always include `createdAt` and `updatedAt` timestamps
- Use `notNull()` explicitly for required fields
- Define foreign key constraints with `references()`
- Infer types with `InferSelectModel` and `InferInsertModel`
- Use relations for complex queries with joins

### Don't

- Use auto-incrementing IDs for public-facing resources
- Skip foreign key constraints
- Store large blobs in the database
- Use `any` types - always infer from schema
- Forget to index frequently queried columns

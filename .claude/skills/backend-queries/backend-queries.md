---
name: Backend Queries
description: Your approach to handling backend queries. Use this skill when working on files where backend queries comes into play.
---

# Backend Queries

This Skill provides Claude Code with specific guidance for querying databases using **Drizzle ORM** query builder.

## Quick Reference

### Select Queries

```typescript
import { db } from '@/db'
import { users } from '@/db/schema'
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
```

### Insert

```typescript
// Single insert with returning
const [newUser] = await db
  .insert(users)
  .values({ email: 'user@example.com', name: 'John' })
  .returning()

// Upsert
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
const [updated] = await db
  .update(users)
  .set({ name: 'New Name', updatedAt: new Date() })
  .where(eq(users.id, userId))
  .returning()
```

### Delete

```typescript
const [deleted] = await db
  .delete(users)
  .where(eq(users.id, userId))
  .returning()
```

### Relations Query

```typescript
const usersWithPosts = await db.query.users.findMany({
  with: {
    posts: true
  }
})
```

### Common Operators

- `eq(column, value)` - Equal
- `and(condition1, condition2)` - AND
- `or(condition1, condition2)` - OR
- `like(column, pattern)` - LIKE
- `desc(column)`, `asc(column)` - ORDER BY

## Full Reference

For complete patterns, see: [backend queries](../../../agent-os/standards/backend/queries.md)

---
name: Backend Migrations
description: Your approach to handling backend migrations. Use this skill when working on files where backend migrations comes into play.
---

# Backend Migrations

This Skill provides Claude Code with specific guidance for database migrations using **Drizzle Kit**.

## Quick Reference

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

### Migration Commands

```bash
# Generate migration from schema changes
bun drizzle-kit generate

# Apply migrations to database
bun drizzle-kit migrate

# Push schema directly (development only)
bun drizzle-kit push

# Open Drizzle Studio (database GUI)
bun drizzle-kit studio
```

### Migration Workflow

1. **Modify schema** in `src/db/schema.ts`
2. **Generate migration**: `bun drizzle-kit generate`
3. **Review migration** in `src/db/migrations/`
4. **Apply migration**: `bun drizzle-kit migrate`

### File Structure

```
src/db/
├── index.ts           # Database connection
├── schema.ts          # All table definitions
└── migrations/        # Generated migrations
    ├── 0000_initial.sql
    └── 0001_add_posts.sql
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

### Best Practices

- Always review generated migrations before applying
- Use `push` only in development
- Commit migrations to version control
- Test migrations on staging before production
- Never edit migrations after they've been applied

## Full Reference

For complete patterns, see: [backend migrations](../../../agent-os/standards/backend/migrations.md)

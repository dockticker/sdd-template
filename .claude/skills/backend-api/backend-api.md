---
name: Backend API
description: Your approach to handling backend API. Use this skill when working on files where backend API comes into play.
---

# Backend API

This Skill provides Claude Code with specific guidance for building APIs using **Elysia** with **Eden Treaty** for end-to-end type safety.

## Quick Reference

### Elysia Route Pattern

```typescript
import { Elysia, t } from 'elysia'

new Elysia({ prefix: '/api/users' })
  .get('/', async () => {
    return await db.select().from(users)
  }, {
    response: t.Array(t.Object({
      id: t.String(),
      email: t.String(),
      name: t.String()
    }))
  })

  .get('/:id', async ({ params, error }) => {
    const [user] = await db.select().from(users).where(eq(users.id, params.id))
    if (!user) return error(404, 'User not found')
    return user
  }, {
    params: t.Object({ id: t.String() })
  })

  .post('/', async ({ body }) => {
    const [newUser] = await db.insert(users).values(body).returning()
    return newUser
  }, {
    body: t.Object({
      email: t.String({ format: 'email' }),
      name: t.String({ minLength: 1 })
    })
  })
```

### Eden Treaty Export

```typescript
// Always export App type for frontend
export const app = new Elysia().use(userRoutes).listen(3000)
export type App = typeof app
```

### Common `t` Validators

- `t.String()`, `t.String({ format: 'email' })`, `t.String({ minLength: 1 })`
- `t.Number()`, `t.Integer()`, `t.Number({ minimum: 0 })`
- `t.Boolean()`
- `t.Object({ ... })`
- `t.Array(t.Object({ ... }))`
- `t.Optional(t.String())`
- `t.Union([t.Literal('a'), t.Literal('b')])`

### Error Handling

```typescript
.get('/:id', async ({ params, error }) => {
  const item = await findItem(params.id)
  if (!item) return error(404, 'Not found')
  if (!item.active) return error(403, 'Forbidden')
  return item
})
```

## Full Reference

For complete patterns, see: [backend API](../../../agent-os/standards/backend/api.md)

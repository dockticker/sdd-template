---
name: Global Validation
description: Your approach to handling global validation. Use this skill when working on files where global validation comes into play.
---

# Global Validation

This Skill provides Claude Code with validation patterns using **Zod** (frontend) and **Elysia `t` schemas** (backend).

## Quick Reference

### Zod Schema (Frontend)

```typescript
import { z } from 'zod'

const userSchema = z.object({
  email: z.string().email('Invalid email address'),
  name: z.string().min(2, 'Name must be at least 2 characters').max(100),
  age: z.number().min(0).optional(),
  role: z.enum(['admin', 'user', 'guest']).default('user')
})

// Type inference
type UserInput = z.infer<typeof userSchema>
```

### Common Zod Validators

```typescript
// Strings
z.string()
z.string().email()
z.string().min(1).max(100)
z.string().url()
z.string().uuid()
z.string().regex(/pattern/)

// Numbers
z.number()
z.number().int()
z.number().positive()
z.number().min(0).max(100)

// Others
z.boolean()
z.date()
z.array(z.string())
z.enum(['a', 'b', 'c'])

// Modifiers
z.string().optional()
z.string().nullable()
z.string().default('value')
```

### React Hook Form + Zod

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'

const { register, handleSubmit, formState: { errors } } = useForm<UserInput>({
  resolver: zodResolver(userSchema),
  defaultValues: {
    role: 'user'
  }
})
```

### Elysia `t` Schema (Backend)

```typescript
import { Elysia, t } from 'elysia'

.post('/users', handler, {
  body: t.Object({
    email: t.String({ format: 'email' }),
    name: t.String({ minLength: 1, maxLength: 100 }),
    age: t.Optional(t.Number({ minimum: 0 })),
    role: t.Union([
      t.Literal('admin'),
      t.Literal('user'),
      t.Literal('guest')
    ])
  }),
  response: t.Object({
    id: t.String(),
    email: t.String(),
    name: t.String()
  })
})
```

### Common `t` Validators

```typescript
// Strings
t.String()
t.String({ format: 'email' })
t.String({ minLength: 1, maxLength: 100 })
t.String({ pattern: '^[a-z]+$' })

// Numbers
t.Number()
t.Integer()
t.Number({ minimum: 0, maximum: 100 })

// Others
t.Boolean()
t.Date()
t.Array(t.String())
t.Literal('value')
t.Union([t.Literal('a'), t.Literal('b')])

// Modifiers
t.Optional(t.String())
t.Nullable(t.String())
```

### Shared Validation Pattern

Define validation in one place, use in both frontend and backend:

```typescript
// src/schemas/user.schema.ts
import { z } from 'zod'

export const userInputSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2).max(100)
})

export type UserInput = z.infer<typeof userInputSchema>
```

```typescript
// Backend: Convert to Elysia t schema
// (or use zod-to-openapi for auto-conversion)
```

### Best Practices

- Validate at system boundaries (API, forms)
- Use Zod for frontend, Elysia `t` for backend
- Share type definitions between frontend/backend
- Show user-friendly error messages
- Validate early, fail fast
- Use schema inference for TypeScript types

## Full Reference

For complete patterns, see: [global validation](../../../agent-os/standards/global/validation.md)

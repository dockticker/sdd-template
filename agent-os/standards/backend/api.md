## API Endpoint Standards (Elysia)

### Core Principles

- **Type Safety**: Use Elysia's built-in type system for end-to-end type safety
- **Schema Validation**: Define request/response schemas using Elysia's `t` validator
- **Eden Treaty**: Export app types for type-safe frontend consumption
- **RESTful Design**: Follow REST principles with resource-based URLs
- **Consistent Naming**: Use lowercase, hyphenated endpoints

---

## Elysia Setup

### Basic Server

```typescript
// src/server/index.ts
import { Elysia } from 'elysia'
import { userRoutes } from './routes/users'
import { cors } from '@elysiajs/cors'

export const app = new Elysia()
  .use(cors())
  .use(userRoutes)
  .listen(3000)

// Export type for Eden Treaty
export type App = typeof app

console.log(`Server running at ${app.server?.hostname}:${app.server?.port}`)
```

### Route Module

```typescript
// src/server/routes/users.ts
import { Elysia, t } from 'elysia'
import { db } from '@/db'
import { users } from '@/db/schema'
import { eq } from 'drizzle-orm'

export const userRoutes = new Elysia({ prefix: '/api/users' })
  // GET all users
  .get('/', async () => {
    return await db.select().from(users)
  }, {
    response: t.Array(t.Object({
      id: t.String(),
      email: t.String(),
      name: t.String()
    }))
  })

  // GET user by ID
  .get('/:id', async ({ params, error }) => {
    const user = await db.select().from(users).where(eq(users.id, params.id))
    if (!user.length) return error(404, 'User not found')
    return user[0]
  }, {
    params: t.Object({
      id: t.String()
    }),
    response: t.Object({
      id: t.String(),
      email: t.String(),
      name: t.String()
    })
  })

  // POST create user
  .post('/', async ({ body }) => {
    const [newUser] = await db.insert(users).values(body).returning()
    return newUser
  }, {
    body: t.Object({
      email: t.String({ format: 'email' }),
      name: t.String({ minLength: 1, maxLength: 100 })
    }),
    response: t.Object({
      id: t.String(),
      email: t.String(),
      name: t.String()
    })
  })

  // PUT update user
  .put('/:id', async ({ params, body, error }) => {
    const [updated] = await db
      .update(users)
      .set(body)
      .where(eq(users.id, params.id))
      .returning()
    if (!updated) return error(404, 'User not found')
    return updated
  }, {
    params: t.Object({ id: t.String() }),
    body: t.Object({
      email: t.String({ format: 'email' }).optional(),
      name: t.String({ minLength: 1 }).optional()
    })
  })

  // DELETE user
  .delete('/:id', async ({ params, error }) => {
    const [deleted] = await db
      .delete(users)
      .where(eq(users.id, params.id))
      .returning()
    if (!deleted) return error(404, 'User not found')
    return { success: true }
  }, {
    params: t.Object({ id: t.String() })
  })
```

---

## Schema Validation with `t`

### Common Validators

```typescript
import { t } from 'elysia'

// String validations
t.String()                              // Basic string
t.String({ format: 'email' })           // Email format
t.String({ minLength: 1, maxLength: 100 }) // Length constraints
t.String({ pattern: '^[a-z]+$' })       // Regex pattern

// Number validations
t.Number()                              // Basic number
t.Number({ minimum: 0 })                // Min value
t.Number({ maximum: 100 })              // Max value
t.Integer()                             // Integer only

// Other types
t.Boolean()
t.Date()
t.Literal('active')                     // Exact value
t.Union([t.Literal('a'), t.Literal('b')]) // Enum-like
t.Optional(t.String())                  // Optional field
t.Nullable(t.String())                  // Can be null

// Object
t.Object({
  id: t.String(),
  email: t.String({ format: 'email' }),
  role: t.Union([t.Literal('admin'), t.Literal('user')])
})

// Array
t.Array(t.Object({ id: t.String() }))
```

### Request/Response Schemas

```typescript
// Define reusable schemas
const UserInput = t.Object({
  email: t.String({ format: 'email' }),
  name: t.String({ minLength: 1 }),
  role: t.Optional(t.Union([t.Literal('admin'), t.Literal('user')]))
})

const UserOutput = t.Object({
  id: t.String(),
  email: t.String(),
  name: t.String(),
  role: t.String(),
  createdAt: t.String()
})

// Use in routes
.post('/users', handler, {
  body: UserInput,
  response: UserOutput
})
```

---

## Eden Treaty Integration

### Export App Type

```typescript
// src/server/index.ts
export const app = new Elysia()
  .use(userRoutes)
  .listen(3000)

export type App = typeof app
```

### Frontend Client

```typescript
// src/lib/api.ts
import { treaty } from '@elysiajs/eden'
import type { App } from '../server'

// Create type-safe client
export const api = treaty<App>('localhost:3000')

// Usage - fully typed!
const { data, error } = await api.users.get()
const { data: user } = await api.users({ id: '123' }).get()
const { data: newUser } = await api.users.post({
  email: 'user@example.com',
  name: 'John'
})
```

### With TanStack Query

```typescript
// src/hooks/useUsers.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { api } from '@/lib/api'

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const { data, error } = await api.users.get()
      if (error) throw error
      return data
    }
  })
}

export function useCreateUser() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (input: { email: string; name: string }) => {
      const { data, error } = await api.users.post(input)
      if (error) throw error
      return data
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] })
    }
  })
}
```

---

## Error Handling

### Using error() Helper

```typescript
.get('/:id', async ({ params, error }) => {
  const user = await findUser(params.id)

  if (!user) {
    return error(404, 'User not found')
  }

  if (!user.active) {
    return error(403, 'User account is disabled')
  }

  return user
})
```

### Custom Error Types

```typescript
import { Elysia, t } from 'elysia'

const app = new Elysia()
  .error({
    USER_NOT_FOUND: 'User not found',
    VALIDATION_ERROR: 'Validation failed'
  })
  .onError(({ code, error, set }) => {
    switch (code) {
      case 'USER_NOT_FOUND':
        set.status = 404
        return { error: 'User not found' }
      case 'VALIDATION_ERROR':
        set.status = 400
        return { error: error.message }
    }
  })
```

---

## Middleware & Plugins

### Authentication Middleware

```typescript
// src/server/middleware/auth.ts
import { Elysia } from 'elysia'

export const authMiddleware = new Elysia()
  .derive(async ({ headers, error }) => {
    const token = headers.authorization?.replace('Bearer ', '')

    if (!token) {
      return error(401, 'Unauthorized')
    }

    const user = await verifyToken(token)
    if (!user) {
      return error(401, 'Invalid token')
    }

    return { user }
  })

// Usage
const app = new Elysia()
  .use(authMiddleware)
  .get('/protected', ({ user }) => {
    // user is available and typed
    return { message: `Hello ${user.name}` }
  })
```

### Request Logging

```typescript
const app = new Elysia()
  .onRequest(({ request }) => {
    console.log(`${request.method} ${request.url}`)
  })
  .onResponse(({ request, set }) => {
    console.log(`${request.method} ${request.url} - ${set.status}`)
  })
```

---

## File Structure

```
src/server/
├── index.ts           # App entry, exports type
├── routes/
│   ├── users.ts       # User endpoints
│   ├── posts.ts       # Post endpoints
│   └── index.ts       # Route aggregation
├── middleware/
│   ├── auth.ts        # Authentication
│   └── logging.ts     # Request logging
├── services/
│   ├── user.service.ts
│   └── post.service.ts
└── schemas/
    ├── user.schema.ts  # Reusable t schemas
    └── post.schema.ts
```

---

## Best Practices

### Do

- Export `App` type for Eden Treaty
- Define schemas for all request/response bodies
- Use `error()` helper for consistent error responses
- Group related routes in modules with `prefix`
- Validate all inputs with `t` schemas

### Don't

- Skip schema validation
- Return untyped responses
- Handle errors inconsistently
- Put all routes in one file
- Ignore type safety

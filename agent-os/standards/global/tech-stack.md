## Tech Stack

This document defines the authoritative technical stack for all projects. All implementations must follow these patterns and use these libraries.

---

### Runtime & Package Manager

- **Runtime:** Bun 1.x (all-in-one JavaScript/TypeScript runtime)
- **Package Manager:** Bun (native, replaces npm/yarn)
- **Configuration:** bunfig.toml

```toml
# bunfig.toml
[install]
auto = true

[test]
coverage = true
timeout = 10000

[run]
auto-install = true
```

---

### Frontend Framework

- **Framework:** React 19
- **Key Patterns:**
  - `useOptimistic` - Optimistic UI updates
  - `useTransition` - Async state management with pending states
  - `use()` hook - Promise/context reading
  - Server Components - Where applicable
  - Form Actions - `<form action={handler}>` pattern

```tsx
// React 19 Form Action Pattern
function UserForm() {
  const [isPending, startTransition] = useTransition();

  async function handleSubmit(formData: FormData) {
    startTransition(async () => {
      await saveUser(formData);
    });
  }

  return (
    <form action={handleSubmit}>
      <input name="email" type="email" />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Saving...' : 'Save'}
      </button>
    </form>
  );
}
```

```tsx
// React 19 Optimistic Updates
function TodoList({ todos, addTodo }) {
  const [optimisticTodos, addOptimistic] = useOptimistic(
    todos,
    (state, newTodo) => [...state, newTodo]
  );

  async function handleAdd(formData: FormData) {
    const newTodo = { id: Date.now(), text: formData.get('text') };
    addOptimistic(newTodo);
    await addTodo(formData);
  }

  return (
    <form action={handleAdd}>
      <input name="text" />
      <button type="submit">Add</button>
    </form>
  );
}
```

---

### Styling

- **Framework:** Tailwind CSS v4
- **Configuration:** CSS-first with `@theme` directive (NO tailwind.config.js)
- **Theme:** Design tokens defined in CSS variables

```css
/* src/styles/globals.css */
@import "tailwindcss";

@theme {
  /* Colors - using oklch for perceptual uniformity */
  --color-primary: oklch(0.7 0.15 250);
  --color-secondary: oklch(0.6 0.1 200);
  --color-accent: oklch(0.8 0.2 150);
  --color-destructive: oklch(0.6 0.25 25);

  /* Typography */
  --font-display: "Inter", sans-serif;
  --font-body: "System UI", sans-serif;
  --font-mono: "JetBrains Mono", monospace;

  /* Spacing */
  --spacing-page: 2rem;
  --spacing-section: 4rem;

  /* Breakpoints */
  --breakpoint-3xl: 120rem;

  /* Animations */
  --ease-smooth: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-snappy: cubic-bezier(0.2, 0, 0, 1);
}
```

---

### UI Components

- **Library:** shadcn/ui (copy-paste components built on Radix)
- **Approach:** Install components as needed, full source control
- **Location:** `src/components/ui/`

```bash
# Install components
bunx shadcn@latest init
bunx shadcn@latest add button input form card dialog
```

```tsx
// Usage with React 19 Actions
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'

<form action={handleSubmit}>
  <Input name="email" type="email" placeholder="Email" />
  <Button type="submit">Submit</Button>
</form>
```

---

### Backend Framework

- **Framework:** Elysia (type-safe, Bun-native)
- **Type Safety:** Eden Treaty for end-to-end types
- **Validation:** Elysia `t` schema validators

```typescript
// src/server/index.ts
import { Elysia, t } from 'elysia'

export const app = new Elysia()
  .post('/users', ({ body }) => createUser(body), {
    body: t.Object({
      email: t.String({ format: 'email' }),
      name: t.String({ minLength: 1, maxLength: 100 })
    }),
    response: t.Object({
      id: t.String(),
      email: t.String(),
      name: t.String(),
      createdAt: t.String()
    })
  })
  .get('/users/:id', ({ params }) => getUser(params.id), {
    params: t.Object({
      id: t.String()
    })
  })
  .listen(3000)

// Export type for Eden Treaty
export type App = typeof app
```

```typescript
// src/client/api.ts - Eden Treaty Client
import { treaty } from '@elysiajs/eden'
import type { App } from '../server'

export const api = treaty<App>('localhost:3000')

// Type-safe API calls
const { data, error } = await api.users.post({
  email: 'user@example.com',
  name: 'John Doe'
})

const { data: user } = await api.users({ id: '123' }).get()
```

---

### Database & ORM

- **Database:** PostgreSQL
- **ORM:** Drizzle ORM (type-safe, Bun-compatible)

```typescript
// src/db/schema.ts
import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core'

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  email: text('email').notNull().unique(),
  name: text('name').notNull(),
  createdAt: timestamp('created_at').defaultNow(),
  updatedAt: timestamp('updated_at').defaultNow()
})

// Type inference
import { InferSelectModel, InferInsertModel } from 'drizzle-orm'
export type User = InferSelectModel<typeof users>
export type NewUser = InferInsertModel<typeof users>
```

```typescript
// src/db/index.ts
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'
import * as schema from './schema'

const client = postgres(process.env.DATABASE_URL!)
export const db = drizzle(client, { schema })
```

---

### Testing

- **Runner:** Bun test (built-in)
- **Config:** bunfig.toml [test] section

```typescript
// src/features/users/users.test.ts
import { describe, test, expect, beforeAll, afterAll } from 'bun:test'
import { app } from '../server'

describe('User API', () => {
  test('POST /users creates user', async () => {
    const response = await app.handle(
      new Request('http://localhost/users', {
        method: 'POST',
        body: JSON.stringify({ email: 'test@example.com', name: 'Test User' }),
        headers: { 'Content-Type': 'application/json' }
      })
    )

    expect(response.status).toBe(200)
    const data = await response.json()
    expect(data.email).toBe('test@example.com')
  })
})
```

---

### Established Libraries (Never Reinvent)

These libraries are the canonical choices. Always use them instead of building custom solutions.

| Need | Library | Usage |
|------|---------|-------|
| **Data Fetching** | TanStack Query v5 | `useQuery`, `useMutation`, cache invalidation |
| **Forms** | React Hook Form v7 | `useForm`, `register`, validation |
| **Validation** | Zod v3 | Schema definition, type inference |
| **Routing** | TanStack Router | Type-safe routes, loaders |
| **Tables** | TanStack Table | Headless table logic |
| **State** | Zustand | Lightweight global state |
| **Date/Time** | date-fns | Date manipulation |
| **Icons** | Lucide React | SVG icon components |
| **Animations** | Framer Motion | Declarative animations |

#### TanStack Query Patterns

```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { api } from '@/lib/api'

// Queries
const { data, isLoading, error } = useQuery({
  queryKey: ['users'],
  queryFn: () => api.users.get()
})

// Mutations with cache invalidation
const queryClient = useQueryClient()
const mutation = useMutation({
  mutationFn: (newUser) => api.users.post(newUser),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] })
  }
})

// Optimistic updates
const mutation = useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    await queryClient.cancelQueries({ queryKey: ['todos'] })
    const previous = queryClient.getQueryData(['todos'])
    queryClient.setQueryData(['todos'], (old) => [...old, newTodo])
    return { previous }
  },
  onError: (err, newTodo, context) => {
    queryClient.setQueryData(['todos'], context.previous)
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['todos'] })
  }
})
```

#### React Hook Form + Zod

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

// Define schema (share with backend Elysia routes)
const userSchema = z.object({
  email: z.string().email('Invalid email'),
  name: z.string().min(2, 'Name too short').max(100, 'Name too long'),
  age: z.number().min(0).optional()
})

type UserFormData = z.infer<typeof userSchema>

function UserForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<UserFormData>({
    resolver: zodResolver(userSchema)
  })

  const onSubmit = (data: UserFormData) => {
    mutation.mutate(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}

      <input {...register('name')} />
      {errors.name && <span>{errors.name.message}</span>}

      <input {...register('age', { valueAsNumber: true })} type="number" />

      <button type="submit">Submit</button>
    </form>
  )
}
```

---

### Project Structure

```
project/
├── src/
│   ├── components/
│   │   ├── ui/           # shadcn/ui components
│   │   └── features/     # Feature-specific components
│   ├── server/
│   │   ├── index.ts      # Elysia app entry
│   │   ├── routes/       # Route definitions
│   │   └── services/     # Business logic
│   ├── db/
│   │   ├── schema.ts     # Drizzle schema
│   │   ├── index.ts      # DB connection
│   │   └── migrations/   # Drizzle migrations
│   ├── lib/
│   │   ├── api.ts        # Eden Treaty client
│   │   └── utils.ts      # Shared utilities
│   ├── styles/
│   │   └── globals.css   # Tailwind v4 with @theme
│   └── types/
│       └── index.ts      # Shared TypeScript types
├── bunfig.toml           # Bun configuration
├── tsconfig.json         # TypeScript config
├── drizzle.config.ts     # Drizzle ORM config
└── package.json
```

---

### TypeScript Configuration

```json
{
  "compilerOptions": {
    "lib": ["ESNext", "DOM", "DOM.Iterable"],
    "target": "ESNext",
    "module": "Preserve",
    "moduleDetection": "force",
    "jsx": "react-jsx",
    "allowJs": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true,
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

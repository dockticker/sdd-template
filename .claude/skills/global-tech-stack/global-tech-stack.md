---
name: Global Tech Stack
description: Your approach to handling global tech stack. Use this skill when working on files where global tech stack comes into play.
---

# Global Tech Stack

This Skill provides Claude Code with the complete technology stack reference for this project.

## Quick Reference

### Runtime & Package Manager

| Tool | Purpose |
|------|---------|
| **Bun** | Runtime, bundler, test runner, package manager |
| **bunfig.toml** | Bun configuration |

### Frontend

| Technology | Purpose |
|------------|---------|
| **React 19** | UI framework |
| **Tailwind CSS v4** | Utility-first CSS (CSS-first config) |
| **shadcn/ui** | Component library (Radix-based) |
| **TanStack Query** | Data fetching & caching |
| **React Hook Form** | Form state management |
| **Zod** | Schema validation |
| **TanStack Router** | Type-safe routing |

### Backend

| Technology | Purpose |
|------------|---------|
| **Elysia** | Type-safe API framework |
| **Eden Treaty** | End-to-end type safety |
| **Drizzle ORM** | Type-safe database queries |
| **PostgreSQL** | Database |

### Key React 19 APIs

```tsx
// Form Actions
<form action={handleSubmit}>

// Optimistic Updates
const [optimistic, addOptimistic] = useOptimistic(items, reducer)

// Async Transitions
const [isPending, startTransition] = useTransition()
```

### Key TanStack Query APIs

```tsx
// Queries
useQuery({ queryKey: ['users'], queryFn: fetchUsers })

// Mutations
useMutation({ mutationFn, onSuccess: () => queryClient.invalidateQueries() })
```

### Key Elysia APIs

```typescript
// Routes with validation
.post('/users', handler, {
  body: t.Object({ email: t.String({ format: 'email' }) }),
  response: t.Object({ id: t.String() })
})

// Export type for Eden
export type App = typeof app
```

### Key Drizzle APIs

```typescript
// Schema
pgTable('users', { id: uuid('id').primaryKey().defaultRandom() })

// Types
type User = InferSelectModel<typeof users>
```

### Established Libraries (Never Reinvent)

| Need | Library |
|------|---------|
| Data Fetching | TanStack Query |
| Forms | React Hook Form + Zod |
| Tables | TanStack Table |
| Routing | TanStack Router |
| State | Zustand or Jotai |
| Date/Time | date-fns |
| Icons | Lucide React |
| Animations | Framer Motion |

### Commands

```bash
bun install          # Install dependencies
bun dev              # Development server
bun build            # Production build
bun test             # Run tests
bun drizzle-kit generate  # Generate migration
bun drizzle-kit migrate   # Apply migration
```

## Full Reference

For complete patterns, see: [global tech stack](../../../agent-os/standards/global/tech-stack.md)

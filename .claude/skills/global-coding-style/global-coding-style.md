---
name: Global Coding Style
description: Your approach to handling global coding style. Use this skill when working on files where global coding style comes into play.
---

# Global Coding Style

This Skill provides Claude Code with coding style guidelines for **TypeScript** with **Bun** runtime.

## Quick Reference

### TypeScript Conventions

```typescript
// Use type inference where possible
const users = await db.select().from(users)  // Type inferred

// Explicit types for function parameters/returns
function createUser(data: NewUser): Promise<User> {
  return db.insert(users).values(data).returning()
}

// Prefer interfaces for object shapes
interface UserInput {
  email: string
  name: string
}

// Use type for unions/intersections
type Role = 'admin' | 'user' | 'guest'
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Variables | camelCase | `const userName` |
| Functions | camelCase | `function getUserById()` |
| Types/Interfaces | PascalCase | `interface UserInput` |
| Constants | UPPER_SNAKE | `const MAX_RETRIES` |
| Files (components) | PascalCase | `UserForm.tsx` |
| Files (utilities) | camelCase | `formatDate.ts` |

### File Structure

```
src/
├── components/
│   └── Users/
│       ├── Users.tsx
│       ├── UserForm.tsx
│       └── index.ts
├── hooks/
│   └── useUsers.ts
├── lib/
│   └── utils.ts
├── types/
│   └── user.types.ts
├── db/
│   ├── schema.ts
│   └── index.ts
└── server/
    └── routes/
        └── users.ts
```

### Import Order

```typescript
// 1. External packages
import { useQuery } from '@tanstack/react-query'
import { z } from 'zod'

// 2. Internal aliases
import { db } from '@/db'
import { Button } from '@/components/ui/button'

// 3. Relative imports
import { UserForm } from './UserForm'
import type { UserInput } from './types'
```

### Export Patterns

```typescript
// Named exports for utilities
export function formatDate(date: Date) { ... }
export function formatCurrency(amount: number) { ... }

// Default export for components
export default function UserForm() { ... }

// Barrel exports in index.ts
export { UserForm } from './UserForm'
export { UserList } from './UserList'
```

### Async/Await

```typescript
// Prefer async/await over .then()
async function fetchUser(id: string) {
  const user = await db.select().from(users).where(eq(users.id, id))
  return user[0]
}

// Handle errors with try/catch
async function createUser(data: NewUser) {
  try {
    const [user] = await db.insert(users).values(data).returning()
    return user
  } catch (error) {
    throw new Error('Failed to create user')
  }
}
```

### Best Practices

- Use `const` by default, `let` only when reassignment needed
- Prefer template literals over string concatenation
- Use optional chaining (`?.`) and nullish coalescing (`??`)
- Avoid `any` - use `unknown` if type is truly unknown
- Keep functions small and focused
- Use early returns to reduce nesting

## Full Reference

For complete patterns, see: [global coding style](../../../agent-os/standards/global/coding-style.md)

---
name: Global Commenting
description: Your approach to handling global commenting. Use this skill when working on files where global commenting comes into play.
---

# Global Commenting

This Skill provides Claude Code with commenting guidelines, including **spec-as-source** `@generated-from` headers.

## Quick Reference

### @generated-from Header (Spec-as-Source)

All files generated from specs MUST include this header:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version 1.0.0
 * @do-not-edit Modify the spec and regenerate
 */
```

### JSDoc for Public APIs

```typescript
/**
 * Creates a new user in the database.
 * @param data - User input data (email, name)
 * @returns The created user with generated ID
 * @throws Error if email already exists
 */
export async function createUser(data: NewUser): Promise<User> {
  // ...
}
```

### Inline Comments (When Needed)

```typescript
// Calculate compound interest with monthly compounding
const rate = annualRate / 12
const periods = years * 12
const amount = principal * Math.pow(1 + rate, periods)
```

### When NOT to Comment

```typescript
// BAD: Obvious from code
// Get the user's name
const name = user.name

// GOOD: Self-documenting code
const userName = user.name
```

### TODO Comments

```typescript
// TODO: Add rate limiting after authentication is implemented
// TODO(#123): Fix edge case when user has no email
```

### Component Documentation

```tsx
/**
 * User profile form with validation.
 * Uses React Hook Form + Zod for form handling.
 *
 * @example
 * <UserForm onSubmit={handleSubmit} defaultValues={user} />
 */
export function UserForm({ onSubmit, defaultValues }: UserFormProps) {
  // ...
}
```

### Type Documentation

```typescript
/**
 * Input for creating or updating a user.
 * Validated with Zod schema on both client and server.
 */
export interface UserInput {
  /** User's email address (must be unique) */
  email: string
  /** Display name (2-100 characters) */
  name: string
  /** Optional user role, defaults to 'user' */
  role?: 'admin' | 'user'
}
```

### Best Practices

- Use `@generated-from` on ALL spec-derived files
- Document "why", not "what" (code shows what)
- Keep comments up-to-date with code changes
- Use JSDoc for public APIs and exported functions
- Avoid commented-out code (use version control)
- Write self-documenting code first, comment second

## Full Reference

For complete patterns, see: [global commenting](../../../agent-os/standards/global/commenting.md)

---
name: Global Error Handling
description: Your approach to handling global error handling. Use this skill when working on files where global error handling comes into play.
---

# Global Error Handling

This Skill provides Claude Code with error handling patterns for **Elysia** backend and **React** frontend.

## Quick Reference

### Elysia Error Handling

```typescript
import { Elysia, t } from 'elysia'

// Using error() helper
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

### Custom Error Types (Elysia)

```typescript
const app = new Elysia()
  .error({
    USER_NOT_FOUND: 'User not found',
    VALIDATION_ERROR: 'Validation failed',
    UNAUTHORIZED: 'Unauthorized'
  })
  .onError(({ code, error, set }) => {
    switch (code) {
      case 'USER_NOT_FOUND':
        set.status = 404
        return { error: 'User not found' }
      case 'VALIDATION_ERROR':
        set.status = 400
        return { error: error.message }
      case 'UNAUTHORIZED':
        set.status = 401
        return { error: 'Unauthorized' }
    }
  })
```

### TanStack Query Error Handling

```tsx
const { data, error, isError } = useQuery({
  queryKey: ['users'],
  queryFn: async () => {
    const { data, error } = await api.users.get()
    if (error) throw error
    return data
  }
})

if (isError) {
  return <ErrorMessage error={error} />
}
```

### Mutation Error Handling

```tsx
const mutation = useMutation({
  mutationFn: (data) => api.users.post(data),
  onError: (error) => {
    toast.error(`Failed to create user: ${error.message}`)
  },
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] })
    toast.success('User created successfully')
  }
})
```

### React Error Boundary

```tsx
import { ErrorBoundary } from 'react-error-boundary'

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  )
}

// Usage
<ErrorBoundary FallbackComponent={ErrorFallback}>
  <App />
</ErrorBoundary>
```

### Form Validation Errors (Zod)

```tsx
const schema = z.object({
  email: z.string().email('Invalid email address'),
  name: z.string().min(2, 'Name must be at least 2 characters')
})

// Errors automatically shown via FormMessage
<FormField
  name="email"
  render={({ field }) => (
    <FormItem>
      <FormLabel>Email</FormLabel>
      <FormControl>
        <Input {...field} />
      </FormControl>
      <FormMessage /> {/* Shows Zod error message */}
    </FormItem>
  )}
/>
```

### Async Error Pattern

```typescript
async function createUser(data: NewUser) {
  try {
    const [user] = await db.insert(users).values(data).returning()
    return { success: true, data: user }
  } catch (error) {
    if (error.code === '23505') { // Unique violation
      return { success: false, error: 'Email already exists' }
    }
    throw error // Re-throw unexpected errors
  }
}
```

### Best Practices

- Use Elysia's `error()` helper for HTTP errors
- Always handle errors in TanStack Query callbacks
- Show user-friendly error messages
- Log errors for debugging (but not sensitive data)
- Use Error Boundaries for React component errors
- Validate input early with Zod schemas

## Full Reference

For complete patterns, see: [global error handling](../../../agent-os/standards/global/error-handling.md)

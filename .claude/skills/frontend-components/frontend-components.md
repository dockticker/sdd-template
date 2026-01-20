---
name: Frontend Components
description: Your approach to handling frontend components. Use this skill when working on files where frontend components comes into play.
---

# Frontend Components

This Skill provides Claude Code with specific guidance for building React components using **React 19** patterns, **TanStack Query**, **React Hook Form**, and **shadcn/ui**.

## Quick Reference

### React 19 Form Actions

```tsx
function ContactForm() {
  async function handleSubmit(formData: FormData) {
    'use server'
    const email = formData.get('email')
    await saveContact({ email })
  }

  return (
    <form action={handleSubmit}>
      <input name="email" type="email" required />
      <button type="submit">Submit</button>
    </form>
  )
}
```

### useOptimistic for Optimistic Updates

```tsx
import { useOptimistic } from 'react'

function TodoList({ todos, addTodo }) {
  const [optimisticTodos, addOptimistic] = useOptimistic(
    todos,
    (state, newTodo) => [...state, newTodo]
  )

  async function handleAdd(formData: FormData) {
    const text = formData.get('text') as string
    addOptimistic({ id: Date.now(), text, pending: true })
    await addTodo(formData)
  }

  return (
    <form action={handleAdd}>
      <input name="text" />
      <button type="submit">Add</button>
    </form>
  )
}
```

### useTransition for Async Operations

```tsx
import { useTransition } from 'react'

function SearchForm() {
  const [isPending, startTransition] = useTransition()

  function handleSearch(formData: FormData) {
    startTransition(async () => {
      const data = await searchAPI(formData.get('query'))
      setResults(data)
    })
  }

  return (
    <form action={handleSearch}>
      <input name="query" disabled={isPending} />
      <button disabled={isPending}>
        {isPending ? 'Searching...' : 'Search'}
      </button>
    </form>
  )
}
```

### TanStack Query

```tsx
// Queries
const { data, isLoading, error } = useQuery({
  queryKey: ['users'],
  queryFn: () => api.users.get()
})

// Mutations
const mutation = useMutation({
  mutationFn: (data) => api.users.post(data),
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['users'] })
  }
})
```

### React Hook Form + Zod

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email(),
  name: z.string().min(2)
})

function MyForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(schema)
  })

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}
    </form>
  )
}
```

### shadcn/ui Components

```tsx
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Form, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form'
```

### Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Custom fetch hooks | TanStack Query |
| Manual form state | React Hook Form |
| `onSubmit` handlers | Form Actions |
| Building UI from scratch | shadcn/ui |

## Full Reference

For complete patterns, see: [frontend components](../../../agent-os/standards/frontend/components.md)

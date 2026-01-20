## UI Component Best Practices

### Core Principles

- **Single Responsibility**: Each component should have one clear purpose and do it well
- **Reusability**: Design components to be reused across different contexts with configurable props
- **Composability**: Build complex UIs by combining smaller, simpler components
- **Clear Interface**: Define explicit, well-documented props with sensible defaults
- **Encapsulation**: Keep internal implementation details private
- **Consistent Naming**: Use clear, descriptive names following team conventions
- **State Management**: Keep state as local as possible; lift only when needed
- **Minimal Props**: Keep props manageable; consider composition if too many

---

## React 19 Patterns

### Form Actions

Use the `action` prop for form handling instead of `onSubmit`:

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

### Optimistic Updates with useOptimistic

Provide immediate UI feedback while mutations complete:

```tsx
import { useOptimistic } from 'react'

function TodoList({ todos, addTodo }) {
  const [optimisticTodos, addOptimistic] = useOptimistic(
    todos,
    (state, newTodo) => [...state, newTodo]
  )

  async function handleAdd(formData: FormData) {
    const text = formData.get('text') as string
    const newTodo = { id: Date.now(), text, pending: true }

    addOptimistic(newTodo)
    await addTodo(formData)
  }

  return (
    <>
      <form action={handleAdd}>
        <input name="text" />
        <button type="submit">Add</button>
      </form>
      <ul>
        {optimisticTodos.map(todo => (
          <li key={todo.id} style={{ opacity: todo.pending ? 0.5 : 1 }}>
            {todo.text}
          </li>
        ))}
      </ul>
    </>
  )
}
```

### Async Transitions with useTransition

Manage pending states for async operations:

```tsx
import { useTransition } from 'react'

function SearchForm() {
  const [isPending, startTransition] = useTransition()
  const [results, setResults] = useState([])

  function handleSearch(formData: FormData) {
    startTransition(async () => {
      const query = formData.get('query')
      const data = await searchAPI(query)
      setResults(data)
    })
  }

  return (
    <>
      <form action={handleSearch}>
        <input name="query" disabled={isPending} />
        <button type="submit" disabled={isPending}>
          {isPending ? 'Searching...' : 'Search'}
        </button>
      </form>
      <Results data={results} />
    </>
  )
}
```

---

## TanStack Query Patterns

### Data Fetching with useQuery

```tsx
import { useQuery } from '@tanstack/react-query'
import { api } from '@/lib/api'

function UserList() {
  const { data: users, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: () => api.users.get()
  })

  if (isLoading) return <Skeleton />
  if (error) return <ErrorMessage error={error} />

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

### Mutations with Cache Invalidation

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query'

function CreateUserButton() {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: (newUser) => api.users.post(newUser),
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ['users'] })
    }
  })

  return (
    <button
      onClick={() => mutation.mutate({ name: 'New User' })}
      disabled={mutation.isPending}
    >
      {mutation.isPending ? 'Creating...' : 'Create User'}
    </button>
  )
}
```

### Optimistic Updates with TanStack Query

```tsx
const mutation = useMutation({
  mutationFn: updateTodo,
  onMutate: async (newTodo) => {
    // Cancel outgoing refetches
    await queryClient.cancelQueries({ queryKey: ['todos'] })

    // Snapshot previous value
    const previous = queryClient.getQueryData(['todos'])

    // Optimistically update
    queryClient.setQueryData(['todos'], (old) => [...old, newTodo])

    return { previous }
  },
  onError: (err, newTodo, context) => {
    // Rollback on error
    queryClient.setQueryData(['todos'], context.previous)
  },
  onSettled: () => {
    // Always refetch after error or success
    queryClient.invalidateQueries({ queryKey: ['todos'] })
  }
})
```

---

## React Hook Form + Zod Patterns

### Basic Form with Validation

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email('Invalid email address'),
  name: z.string().min(2, 'Name must be at least 2 characters'),
  age: z.number().min(0).optional()
})

type FormData = z.infer<typeof schema>

function UserForm({ onSubmit }) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting }
  } = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: {
      email: '',
      name: ''
    }
  })

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input {...register('email')} placeholder="Email" />
        {errors.email && <span className="text-red-500">{errors.email.message}</span>}
      </div>

      <div>
        <input {...register('name')} placeholder="Name" />
        {errors.name && <span className="text-red-500">{errors.name.message}</span>}
      </div>

      <div>
        <input
          {...register('age', { valueAsNumber: true })}
          type="number"
          placeholder="Age"
        />
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Saving...' : 'Save'}
      </button>
    </form>
  )
}
```

### Form with TanStack Query Mutation

```tsx
function CreateUserForm() {
  const queryClient = useQueryClient()

  const mutation = useMutation({
    mutationFn: (data: FormData) => api.users.post(data),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['users'] })
    }
  })

  const { register, handleSubmit, reset, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(schema)
  })

  const onSubmit = (data: FormData) => {
    mutation.mutate(data, {
      onSuccess: () => reset()
    })
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* form fields */}
      {mutation.error && <div className="text-red-500">Error: {mutation.error.message}</div>}
      <button type="submit" disabled={mutation.isPending}>
        {mutation.isPending ? 'Creating...' : 'Create'}
      </button>
    </form>
  )
}
```

---

## shadcn/ui Patterns

### Installation

```bash
bunx shadcn@latest init
bunx shadcn@latest add button input form card dialog toast
```

### Form with shadcn/ui Components

```tsx
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form'

function UserForm() {
  const form = useForm<FormData>({
    resolver: zodResolver(schema)
  })

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input placeholder="email@example.com" {...field} />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">Submit</Button>
      </form>
    </Form>
  )
}
```

---

## Component File Structure

```
src/components/
├── ui/                      # shadcn/ui components
│   ├── button.tsx
│   ├── input.tsx
│   └── form.tsx
└── features/
    └── Users/
        ├── Users.tsx        # Main container with query
        ├── UserList.tsx     # List with optimistic updates
        ├── UserForm.tsx     # Form with React Hook Form
        ├── UserCard.tsx     # Individual user display
        ├── Users.test.tsx   # Bun tests
        └── index.ts         # Barrel export
```

---

## Anti-Patterns to Avoid

| Don't | Do Instead |
|-------|------------|
| Custom fetch hooks | TanStack Query |
| Manual form state | React Hook Form |
| Custom validation | Zod schemas |
| Prop drilling for state | Zustand or TanStack Query |
| Building UI from scratch | shadcn/ui components |
| Manual loading states | useTransition, useMutation.isPending |

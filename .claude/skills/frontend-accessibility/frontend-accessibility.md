---
name: Frontend Accessibility
description: Your approach to handling frontend accessibility. Use this skill when working on files where frontend accessibility comes into play.
---

# Frontend Accessibility

This Skill provides Claude Code with specific guidance for building accessible components with **React 19** and **shadcn/ui** (built on Radix primitives).

## Quick Reference

### Accessible Form Actions (React 19)

```tsx
function ContactForm() {
  return (
    <form action={handleSubmit}>
      <label htmlFor="email">Email Address</label>
      <input
        id="email"
        name="email"
        type="email"
        required
        aria-describedby="email-hint"
      />
      <span id="email-hint" className="text-sm text-muted">
        We'll never share your email
      </span>
      <button type="submit">Submit</button>
    </form>
  )
}
```

### shadcn/ui Form (Accessible by Default)

```tsx
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '@/components/ui/form'

<Form {...form}>
  <FormField
    control={form.control}
    name="email"
    render={({ field }) => (
      <FormItem>
        <FormLabel>Email</FormLabel>
        <FormControl>
          <Input {...field} />
        </FormControl>
        <FormMessage /> {/* Auto-links error to input */}
      </FormItem>
    )}
  />
</Form>
```

### Keyboard Navigation

shadcn/ui components (Radix-based) handle keyboard navigation automatically:
- `Tab` / `Shift+Tab` - Focus navigation
- `Enter` / `Space` - Activate buttons
- `Arrow keys` - Navigate menus, selects
- `Escape` - Close modals, popovers

### Loading States with useTransition

```tsx
function SearchForm() {
  const [isPending, startTransition] = useTransition()

  return (
    <form action={handleSearch}>
      <input
        name="query"
        disabled={isPending}
        aria-busy={isPending}
      />
      <button
        type="submit"
        disabled={isPending}
        aria-disabled={isPending}
      >
        {isPending ? 'Searching...' : 'Search'}
      </button>
    </form>
  )
}
```

### ARIA Landmarks

```tsx
<header role="banner">
  <nav aria-label="Main navigation">...</nav>
</header>

<main role="main">
  <article>...</article>
</main>

<footer role="contentinfo">...</footer>
```

### Focus Management

```tsx
import { useRef, useEffect } from 'react'

function Modal({ isOpen }) {
  const closeRef = useRef<HTMLButtonElement>(null)

  useEffect(() => {
    if (isOpen) closeRef.current?.focus()
  }, [isOpen])

  return (
    <Dialog>
      <DialogContent>
        <button ref={closeRef}>Close</button>
      </DialogContent>
    </Dialog>
  )
}
```

### Accessible Icons

```tsx
// Decorative icon
<Icon aria-hidden="true" />

// Meaningful icon
<button aria-label="Close dialog">
  <XIcon aria-hidden="true" />
</button>
```

### Best Practices

- Use semantic HTML elements (`button`, `nav`, `main`, `article`)
- Always provide `label` or `aria-label` for form inputs
- Use shadcn/ui components (Radix-based, accessible by default)
- Test with keyboard navigation
- Ensure color contrast meets WCAG guidelines
- Provide focus indicators (don't remove `outline`)

## Full Reference

For complete patterns, see: [frontend accessibility](../../../agent-os/standards/frontend/accessibility.md)

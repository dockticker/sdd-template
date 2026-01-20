---
name: Frontend CSS
description: Your approach to handling frontend CSS. Use this skill when working on files where frontend CSS comes into play.
---

# Frontend CSS

This Skill provides Claude Code with specific guidance for styling using **Tailwind CSS v4** with CSS-first configuration.

## Quick Reference

### CSS Entry Point

```css
/* src/styles/globals.css */
@import "tailwindcss";

@theme {
  /* Colors */
  --color-primary: oklch(0.7 0.15 250);
  --color-primary-hover: oklch(0.65 0.15 250);
  --color-background: oklch(1 0 0);
  --color-foreground: oklch(0.15 0.01 250);

  /* Typography */
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

  /* Spacing */
  --spacing-1: 0.25rem;
  --spacing-2: 0.5rem;
  --spacing-4: 1rem;
  --spacing-8: 2rem;

  /* Border Radius */
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
}
```

### No JavaScript Config Needed

Tailwind v4 uses CSS-first configuration. Delete `tailwind.config.js`.

### Utility Class Pattern

```tsx
import { cn } from '@/lib/utils'

function Card({ children, className }) {
  return (
    <div className={cn(
      "rounded-lg border bg-card p-6 shadow-sm",
      className
    )}>
      {children}
    </div>
  )
}
```

### cn() Utility

```typescript
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

### Conditional Classes

```tsx
<button className={cn(
  "inline-flex items-center justify-center rounded-md font-medium",
  {
    'bg-primary text-white': variant === 'default',
    'bg-destructive text-white': variant === 'destructive',
    'border bg-transparent': variant === 'outline',
  },
  {
    'h-8 px-3 text-sm': size === 'sm',
    'h-10 px-4': size === 'md',
    'h-12 px-6 text-lg': size === 'lg',
  }
)}>
```

### Responsive Design

```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {items.map(item => <Card key={item.id} />)}
</div>
```

### Dark Mode

```css
@media (prefers-color-scheme: dark) {
  :root {
    --color-background: oklch(0.15 0.01 250);
    --color-foreground: oklch(0.95 0 0);
  }
}
```

### Best Practices

- Use utilities directly in components
- Define design tokens in `@theme`
- Use `cn()` for conditional classes
- Keep custom CSS minimal
- Never use `@apply` excessively

## Full Reference

For complete patterns, see: [frontend CSS](../../../agent-os/standards/frontend/css.md)

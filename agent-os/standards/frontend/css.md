## CSS Best Practices (Tailwind CSS v4)

### Core Principles

- **Utility-First**: Use Tailwind utilities directly in components
- **CSS-First Configuration**: Define design tokens in CSS, not JavaScript
- **Minimal Custom CSS**: Leverage utilities; custom CSS only for complex animations
- **Design System**: Use `@theme` to establish consistent design tokens

---

## Tailwind CSS v4 Setup

### Installation

```bash
bun add tailwindcss @tailwindcss/postcss
```

### PostCSS Configuration

```js
// postcss.config.js
export default {
  plugins: ["@tailwindcss/postcss"]
}
```

### CSS Entry Point

```css
/* src/styles/globals.css */
@import "tailwindcss";
```

**No `tailwind.config.js` needed** - configuration is CSS-first.

---

## CSS-First Configuration with @theme

Define all design tokens directly in CSS:

```css
/* src/styles/globals.css */
@import "tailwindcss";

@theme {
  /* Colors - using oklch for perceptual uniformity */
  --color-primary: oklch(0.7 0.15 250);
  --color-primary-hover: oklch(0.65 0.15 250);
  --color-secondary: oklch(0.6 0.1 200);
  --color-accent: oklch(0.8 0.2 150);
  --color-destructive: oklch(0.6 0.25 25);
  --color-muted: oklch(0.95 0.01 250);
  --color-muted-foreground: oklch(0.5 0.01 250);

  /* Background & Foreground */
  --color-background: oklch(1 0 0);
  --color-foreground: oklch(0.15 0.01 250);

  /* Typography */
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

  /* Font Sizes */
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;

  /* Spacing Scale */
  --spacing-px: 1px;
  --spacing-0: 0;
  --spacing-1: 0.25rem;
  --spacing-2: 0.5rem;
  --spacing-3: 0.75rem;
  --spacing-4: 1rem;
  --spacing-6: 1.5rem;
  --spacing-8: 2rem;
  --spacing-12: 3rem;
  --spacing-16: 4rem;

  /* Border Radius */
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  --radius-xl: 0.75rem;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);

  /* Breakpoints */
  --breakpoint-sm: 640px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1280px;
  --breakpoint-2xl: 1536px;

  /* Animations */
  --ease-smooth: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-snappy: cubic-bezier(0.2, 0, 0, 1);
  --ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
```

---

## Dark Mode

Use CSS custom properties for dark mode:

```css
@theme {
  /* Light mode (default) */
  --color-background: oklch(1 0 0);
  --color-foreground: oklch(0.15 0.01 250);
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-background: oklch(0.15 0.01 250);
    --color-foreground: oklch(0.95 0 0);
  }
}

/* Or use Tailwind's dark: variant */
```

In components:

```tsx
<div className="bg-background text-foreground dark:bg-slate-900">
  Content
</div>
```

---

## Component Styling Patterns

### Basic Component

```tsx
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

### Conditional Classes

Use the `cn` utility (from shadcn/ui or clsx):

```tsx
import { cn } from '@/lib/utils'

function Button({ variant = 'default', size = 'md', className, ...props }) {
  return (
    <button
      className={cn(
        // Base styles
        "inline-flex items-center justify-center rounded-md font-medium transition-colors",
        // Variants
        {
          'bg-primary text-white hover:bg-primary-hover': variant === 'default',
          'bg-destructive text-white hover:bg-destructive/90': variant === 'destructive',
          'border bg-transparent hover:bg-muted': variant === 'outline',
        },
        // Sizes
        {
          'h-8 px-3 text-sm': size === 'sm',
          'h-10 px-4': size === 'md',
          'h-12 px-6 text-lg': size === 'lg',
        },
        className
      )}
      {...props}
    />
  )
}
```

### Responsive Design

```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  {items.map(item => (
    <Card key={item.id}>{item.name}</Card>
  ))}
</div>
```

### Animation with Tailwind

```tsx
// Hover effects
<button className="transition-transform hover:scale-105">
  Click me
</button>

// Enter animation
<div className="animate-in fade-in slide-in-from-bottom-4 duration-300">
  Content
</div>
```

---

## Utility Function

Create a `cn` utility for merging classes:

```ts
// src/lib/utils.ts
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

---

## Best Practices

### Do

- Use utility classes directly in components
- Define design tokens in `@theme`
- Use `cn()` for conditional classes
- Leverage Tailwind's responsive prefixes (`sm:`, `md:`, `lg:`)
- Use `dark:` variant for dark mode
- Keep custom CSS minimal

### Don't

- Create a `tailwind.config.js` (use CSS-first)
- Use `@apply` excessively (defeats utility-first purpose)
- Override Tailwind's default scale without good reason
- Mix different CSS methodologies
- Write custom CSS for things Tailwind handles

---

## File Structure

```
src/
├── styles/
│   └── globals.css      # Tailwind import + @theme
├── lib/
│   └── utils.ts         # cn() utility
└── components/
    └── ui/              # shadcn/ui components (pre-styled)
```

---

## Performance

Tailwind v4 automatically:
- Tree-shakes unused styles
- Generates minimal CSS
- No purge configuration needed

For production:
```bash
bun run build  # CSS is automatically optimized
```

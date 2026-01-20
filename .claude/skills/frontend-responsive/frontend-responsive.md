---
name: Frontend Responsive
description: Your approach to handling frontend responsive. Use this skill when working on files where frontend responsive comes into play.
---

# Frontend Responsive

This Skill provides Claude Code with specific guidance for responsive design using **Tailwind CSS v4** breakpoints.

## Quick Reference

### Breakpoints (Tailwind v4)

```css
@theme {
  --breakpoint-sm: 640px;
  --breakpoint-md: 768px;
  --breakpoint-lg: 1024px;
  --breakpoint-xl: 1280px;
  --breakpoint-2xl: 1536px;
}
```

### Mobile-First Approach

Base styles are mobile. Use breakpoint prefixes for larger screens:

```tsx
<div className="
  w-full              /* Mobile: full width */
  md:w-1/2            /* Tablet: half width */
  lg:w-1/3            /* Desktop: third width */
">
```

### Responsive Grid

```tsx
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
  {items.map(item => <Card key={item.id} />)}
</div>
```

### Responsive Spacing

```tsx
<section className="
  px-4 py-8            /* Mobile */
  md:px-8 md:py-12     /* Tablet */
  lg:px-16 lg:py-16    /* Desktop */
">
```

### Responsive Typography

```tsx
<h1 className="
  text-2xl             /* Mobile */
  md:text-3xl          /* Tablet */
  lg:text-4xl          /* Desktop */
  font-bold
">
```

### Show/Hide by Breakpoint

```tsx
{/* Mobile only */}
<nav className="block md:hidden">Mobile Nav</nav>

{/* Tablet and up */}
<nav className="hidden md:block">Desktop Nav</nav>
```

### Responsive Flexbox

```tsx
<div className="
  flex flex-col        /* Mobile: stack vertically */
  md:flex-row          /* Tablet+: side by side */
  gap-4
">
  <aside className="w-full md:w-64">Sidebar</aside>
  <main className="flex-1">Content</main>
</div>
```

### Container Pattern

```tsx
<div className="container mx-auto px-4 md:px-6 lg:px-8">
  {/* Centered content with responsive padding */}
</div>
```

### Best Practices

- Design mobile-first, enhance for larger screens
- Use semantic breakpoints (not arbitrary values)
- Test at each breakpoint during development
- Avoid too many breakpoint variations
- Consider touch vs. mouse interactions

## Full Reference

For complete patterns, see: [frontend responsive](../../../agent-os/standards/frontend/responsive.md)

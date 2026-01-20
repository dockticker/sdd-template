---
name: Global Conventions
description: Your approach to handling global conventions. Use this skill when working on files where global conventions comes into play.
---

# Global Conventions

This Skill provides Claude Code with project conventions for **Bun** projects.

## Quick Reference

### Project Structure

```
project-root/
├── src/
│   ├── components/      # React components
│   │   └── ui/          # shadcn/ui components
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utility functions
│   ├── types/           # TypeScript types
│   ├── db/              # Drizzle schema & migrations
│   │   ├── schema.ts
│   │   ├── index.ts
│   │   └── migrations/
│   ├── server/          # Elysia backend
│   │   ├── index.ts
│   │   └── routes/
│   └── styles/          # CSS (Tailwind)
│       └── globals.css
├── public/              # Static assets
├── test/                # Test setup & fixtures
├── agent-os/            # Specs & standards
│   ├── specs/           # Feature specifications
│   └── standards/       # Coding standards
├── bunfig.toml          # Bun configuration
├── drizzle.config.ts    # Drizzle configuration
├── tsconfig.json        # TypeScript configuration
└── package.json
```

### bunfig.toml

```toml
[install]
production = false

[test]
coverage = true
timeout = 10000
preload = ["./test/setup.ts"]
```

### Path Aliases (tsconfig.json)

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/db": ["./src/db"],
      "@/db/*": ["./src/db/*"]
    }
  }
}
```

### Environment Variables

```bash
# .env
DATABASE_URL=postgres://user:pass@localhost:5432/db
```

```typescript
// Access in code
const url = process.env.DATABASE_URL!
```

### Barrel Exports (index.ts)

```typescript
// src/components/Users/index.ts
export { UserForm } from './UserForm'
export { UserList } from './UserList'
export { UserCard } from './UserCard'
export type { UserFormProps } from './UserForm'
```

### Co-located Tests

```
src/components/Users/
├── Users.tsx
├── UserForm.tsx
├── UserForm.test.tsx    # Test next to component
└── index.ts
```

### Script Conventions (package.json)

```json
{
  "scripts": {
    "dev": "bun run --hot src/index.ts",
    "build": "bun build ./src/index.ts --outdir ./dist",
    "test": "bun test",
    "test:watch": "bun test --watch",
    "db:generate": "bun drizzle-kit generate",
    "db:migrate": "bun drizzle-kit migrate",
    "db:push": "bun drizzle-kit push",
    "db:studio": "bun drizzle-kit studio"
  }
}
```

### Best Practices

- Use path aliases (`@/`) instead of relative paths
- Co-locate tests with source files
- Use barrel exports for clean imports
- Keep environment variables in `.env`
- Follow the established directory structure

## Full Reference

For complete patterns, see: [global conventions](../../../agent-os/standards/global/conventions.md)

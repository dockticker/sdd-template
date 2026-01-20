---
description: Research established libraries and best practices before writing a spec. MANDATORY before /write-spec.
---

# Research for Spec

Before specifying any feature, research documentation and best practices to ensure we use established libraries.

Follow the workflow in: `agent-os/commands/research-for-spec/research-for-spec.md`

## Quick Start

1. **Identify needs** from the feature request
2. **Map needs to libraries** (TanStack Query, React Hook Form, etc.)
3. **Query documentation** for best practices
4. **Document findings** in `planning/research.md`

## Canonical Libraries

| Need | Use |
|------|-----|
| Data Fetching | TanStack Query |
| Forms | React Hook Form + Zod |
| Tables | TanStack Table |
| UI | shadcn/ui |
| State | Zustand |

Never build custom when a library exists.

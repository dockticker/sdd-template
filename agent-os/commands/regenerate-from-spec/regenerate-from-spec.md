# Regenerate from Spec

**Spec-as-Source**: When a spec changes, regenerate all derived code from it. Humans edit specs, not code.

## Purpose

Regenerate all code artifacts when a specification is modified. This ensures:
1. Code always matches the spec
2. Changes flow from spec to code, not vice versa
3. Derived artifacts stay in sync

---

## Workflow

### Step 1: Read the Spec

Load the specification and extract:
- Version info from metadata comments
- Derived Artifacts table
- Type Definitions
- API Contract
- Component Hierarchy
- Libraries to Use

```bash
# Read the spec
cat agent-os/specs/[spec-name]/spec.md
```

### Step 2: Parse Derived Artifacts

Extract the list of files to regenerate from the "Derived Artifacts" section:

```markdown
| Artifact | Path | Purpose |
|----------|------|---------|
| Types | `src/types/users.types.ts` | TypeScript interfaces |
| API Routes | `src/server/routes/users.ts` | Elysia endpoints |
| Components | `src/components/Users/` | React components |
```

### Step 3: Regenerate Each Artifact

For each artifact in the table:

#### 3.1 Generate Types (`src/types/[feature].types.ts`)

Based on Type Definitions section:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version 1.0.0
 * @do-not-edit Modify the spec and regenerate instead
 */

// Types generated from spec
export interface [Feature]Input {
  // from spec
}

export interface [Feature]Output {
  // from spec
}
```

#### 3.2 Generate API Routes (`src/server/routes/[feature].ts`)

Based on API Contract section:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version 1.0.0
 * @do-not-edit Modify the spec and regenerate instead
 */

import { Elysia, t } from 'elysia'
import type { [Feature]Input, [Feature]Output } from '@/types/[feature].types'

export const [feature]Routes = new Elysia({ prefix: '/api/[feature]' })
  .post('/', handler, {
    body: t.Object({ /* from spec */ }),
    response: t.Object({ /* from spec */ })
  })
```

#### 3.3 Generate Components (`src/components/[Feature]/`)

Based on Component Hierarchy section:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version 1.0.0
 * @do-not-edit Modify the spec and regenerate instead
 */

// Using libraries from "Libraries to Use" section
import { useQuery, useMutation } from '@tanstack/react-query'
import { useForm } from 'react-hook-form'
// etc.
```

#### 3.4 Generate Tests (`src/[feature]/*.test.ts`)

Based on requirements:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version 1.0.0
 * @do-not-edit Modify the spec and regenerate instead
 */

import { describe, test, expect } from 'bun:test'
```

### Step 4: Update Spec Version

Increment the spec version and update timestamp:

```markdown
<!-- @spec-version: 1.0.1 -->
<!-- @last-modified: [new ISO timestamp] -->
```

### Step 5: Validate Generation

After generation, run validation:
- Check all derived artifacts exist
- Verify `@generated-from` headers are present
- Run type checking
- Run tests

---

## Generated File Header

ALL generated files MUST include this header:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version [version from spec]
 * @do-not-edit Modify the spec and regenerate instead
 */
```

---

## Important Rules

1. **Never manually edit generated files** - Edit the spec instead
2. **Always include @generated-from header** - Enables drift detection
3. **Follow library patterns from spec** - Use libraries listed in "Libraries to Use"
4. **Match types exactly** - Code types must match Type Definitions
5. **Match routes exactly** - API routes must match API Contract

---

## Output

After regeneration:

```
Regeneration complete for: [spec-name]

Files regenerated:
  ✅ src/types/[feature].types.ts
  ✅ src/server/routes/[feature].ts
  ✅ src/components/[Feature]/[Feature].tsx
  ✅ src/components/[Feature]/[Feature]Form.tsx
  ✅ src/components/[Feature]/[Feature].test.tsx

Spec version: 1.0.0 → 1.0.1
Generated at: [timestamp]

Run /validate-spec-code to verify sync status.
```

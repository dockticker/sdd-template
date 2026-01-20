# Agent-OS: Spec-as-Source Development Guide

## Overview

The agent-os framework implements a **spec-as-source** development methodology where specifications are the single source of truth for code generation. This ensures traceability, maintainability, and consistent synchronization between documentation and implementation.

---

## PART 1: Creating a Product with Spec-as-Source Development

### Step 1: Plan the Product (`/agent-os:plan-product`)

**Purpose:** Establish product vision, strategy, and technical foundations.

**What it creates:**
- `agent-os/product/mission.md` - Product pitch, user personas, problem statement, differentiators
- `agent-os/product/roadmap.md` - Ordered feature checklist with effort estimates (XS to XL)
- `agent-os/product/tech-stack.md` - All technical stack decisions

**Process:**
1. Provide product idea and key features (minimum 3)
2. Describe target users with use cases
3. Specify tech stack preferences
4. Agent generates all three product documents

---

### Step 2: Shape the Spec (`/agent-os:shape-spec`)

**Purpose:** Gather detailed requirements for a single feature before writing the formal specification.

**What it creates:**
- `agent-os/specs/YYYY-MM-DD-feature-name/` - Dated spec folder
- `agent-os/specs/.../planning/initialization.md` - Raw feature idea
- `agent-os/specs/.../planning/requirements.md` - Complete requirements document
- `agent-os/specs/.../planning/visuals/` - Mockups, wireframes, screenshots

**Process:**
1. Provide feature description (or select next roadmap item)
2. Answer 4-8 targeted clarifying questions
3. **MANDATORY:** Provide visual assets (mockups, wireframes)
4. Agent identifies existing code to reuse
5. Agent documents all findings to requirements.md

---

### Step 3: Research Libraries (`/agent-os:research-for-spec`)

**Purpose:** Research established libraries and best practices before writing the spec.

**What it creates:**
- `agent-os/specs/.../planning/research.md` - Library decisions and integration patterns

**Canonical library mapping:**
| Need | Library |
|------|---------|
| Data Fetching | TanStack Query |
| Forms | React Hook Form + Zod |
| Tables | TanStack Table |
| UI Components | shadcn/ui |
| State Management | Zustand |

**Process:**
1. Agent identifies feature needs
2. Maps needs to canonical libraries
3. Queries documentation for best practices
4. Documents integration approaches

---

### Step 4: Write the Spec (`/agent-os:write-spec`)

**Purpose:** Create the comprehensive technical specification - the single source of truth.

**What it creates:**
- `agent-os/specs/.../spec.md` - The formal specification

**Spec template structure:**
```markdown
# Specification: [Feature Name]

<!-- @spec-version: 1.0.0 -->
<!-- @created-at: [timestamp] -->
<!-- @last-modified: [timestamp] -->

## Goal
## User Stories (2-3 max)
## Derived Artifacts (files to generate with paths)
## Type Definitions (TypeScript interfaces)
## API Contract (HTTP methods, paths, schemas)
## Component Hierarchy (React component tree)
## Libraries to Use (from research.md)
## Specific Requirements (up to 10 groups)
## Visual Design (references to visuals/)
## Existing Code to Leverage
## Out of Scope
```

**Critical:** No actual code in spec - only descriptions and requirements.

---

### Step 5: Create Tasks (`/agent-os:create-tasks`)

**Purpose:** Break the specification into actionable, ordered implementation tasks.

**What it creates:**
- `agent-os/specs/.../tasks.md` - Task breakdown with dependencies

**Task group structure:**
```
Task Group 1: Database Layer
  1.0 Complete database layer
    1.1 Write 2-8 focused tests
    1.2 Create models
    1.3 Run tests

Task Group 2: API Layer (depends on Group 1)
  2.0 Complete API layer
    2.1 Write 2-8 focused tests
    2.2 Create controllers
    2.3 Run tests

Task Group 3: Frontend (depends on Group 2)
  3.0 Complete UI components
    3.1 Write 2-8 focused tests
    3.2 Create components
    3.3 Run tests

Task Group 4: Testing (depends on Groups 1-3)
  4.0 Fill testing gaps
    4.1 Add max 10 additional tests
```

---

### Step 6: Implement Tasks (`/agent-os:implement-tasks`)

**Purpose:** Execute implementation of task groups.

**What it creates:**
- All code files (with `@generated-from` headers)
- Updated `tasks.md` (checkboxes marked complete)
- `agent-os/specs/.../verification/screenshots/` - UI test screenshots
- `agent-os/specs/.../verifications/final-verification.html` - Verification report
- Updated `agent-os/product/roadmap.md` (feature marked complete)

**Generated file header:**
```typescript
/**
 * @generated-from agent-os/specs/[spec]/spec.md
 * @spec-version 1.0.0
 * @do-not-edit Modify the spec and regenerate
 */
```

**Alternative:** Use `/agent-os:orchestrate-tasks` for multi-agent parallel implementation.

---

## PART 2: Fixing Bugs After Spec Implementation

The spec-as-source philosophy has a specific workflow for handling bugs and changes after initial implementation.

### Understanding Drift

**Drift** occurs when generated code is manually edited without updating the source spec. The system detects drift through:
1. `@generated-from` header analysis
2. `@spec-version` comparison
3. Content diff against spec expectations

**Drift status types:**
| Status | Meaning | Action |
|--------|---------|--------|
| `SYNCED` | Code matches spec | None needed |
| `DRIFT` | Manual edits detected | Update spec OR regenerate |
| `MISSING` | File doesn't exist | Regenerate |
| `OUTDATED` | Old spec version | Regenerate |
| `UNTRACKED` | No header | May need tracking |

---

### Bug Fix Workflow

#### Option A: Keep the Fix (Update Spec First)

**Use when:** The bug fix represents a legitimate change that should be documented.

1. **Make the fix** in the code
2. **Run** `/agent-os:spec-status` or `/agent-os:validate-spec-code`
3. **See DRIFT detected** for the modified file
4. **Update `spec.md`** to reflect the change (add new route, modify type, etc.)
5. **Run** `/agent-os:regenerate-from-spec`
6. **Verify** status shows `SYNCED`

**Example scenario:**
```
Bug: DELETE route missing from users API
Fix: Added DELETE /api/users/:id manually

spec-status shows: DRIFT in src/server/routes/users.ts

Action:
1. Update spec.md API Contract to include DELETE route
2. Run /regenerate-from-spec
3. All files regenerated with official DELETE route
```

#### Option B: Discard Changes (Sync with Spec)

**Use when:** The manual edit was accidental or incorrect.

1. **Detect drift** via `/agent-os:validate-spec-code`
2. **Run** `/agent-os:regenerate-from-spec`
3. **Code regenerated** from current spec (manual edits discarded)
4. **Verify** status shows `SYNCED`

---

### Monitoring Commands

#### `/agent-os:spec-status`
**Purpose:** Quick overview of all specs and their sync status.

**Output:**
```
agent-os/specs/2025-01-15-user-auth/
  spec.md v1.0.0 ✅ SYNCED

agent-os/specs/2025-01-18-dashboard/
  spec.md v1.2.0 ⚠️ DRIFT (3 files)
    - src/components/Dashboard/Stats.tsx
    - src/server/routes/dashboard.ts
    - src/types/dashboard.types.ts
```

#### `/agent-os:validate-spec-code`
**Purpose:** Detailed drift detection for a specific spec.

**Output shows:**
- Each artifact's sync status
- Specific lines where changes occurred
- Expected vs actual content
- Recommendations

---

### Complete Post-Implementation Workflow

```
Development Phase
        ↓
Implementation Complete (all tasks marked [x])
        ↓
Run /spec-status → Check all specs
        ↓
    If DRIFT detected:
        ├─ Intentional? → Update spec.md → /regenerate-from-spec
        └─ Accidental? → /regenerate-from-spec (discards changes)
        ↓
All specs show ✅ SYNCED
        ↓
Commit code
        ↓
Bug Found Later
        ↓
Fix bug in code
        ↓
Run /spec-status → DRIFT detected
        ↓
Update spec.md with bug fix documentation
        ↓
/regenerate-from-spec
        ↓
✅ SYNCED - Bug fix is now official
```

---

## PART 3: Complete Command Reference

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `/agent-os:plan-product` | Create product vision and roadmap | Starting a new product |
| `/agent-os:shape-spec` | Gather requirements for a feature | Before writing any spec |
| `/agent-os:research-for-spec` | Research libraries and patterns | Before writing spec |
| `/agent-os:write-spec` | Create formal specification | After requirements gathered |
| `/agent-os:create-tasks` | Break spec into tasks | After spec written |
| `/agent-os:implement-tasks` | Execute implementation | Ready to code |
| `/agent-os:orchestrate-tasks` | Multi-agent parallel implementation | Large features |
| `/agent-os:spec-status` | Check sync status of all specs | Regular monitoring |
| `/agent-os:validate-spec-code` | Detailed drift detection | When DRIFT found |
| `/agent-os:regenerate-from-spec` | Regenerate code from spec | Spec changed or fix drift |

---

## Key Files Reference

```
agent-os/
├── config.yml                        # System configuration
├── product/
│   ├── mission.md                    # Product vision
│   ├── roadmap.md                    # Feature checklist
│   └── tech-stack.md                 # Technical decisions
├── specs/
│   └── YYYY-MM-DD-feature-name/
│       ├── spec.md                   # THE SOURCE OF TRUTH
│       ├── tasks.md                  # Implementation tasks
│       ├── orchestration.yml         # Multi-agent assignments
│       ├── planning/
│       │   ├── initialization.md     # Raw idea
│       │   ├── requirements.md       # Q&A and requirements
│       │   ├── research.md           # Library research
│       │   └── visuals/              # Mockups, wireframes
│       └── verification/
│           ├── screenshots/          # UI test screenshots
│           └── final-verification.html
└── standards/                        # Coding standards (become skills)
```

---

## Core Philosophy

1. **Specs are authoritative** - Code is derived from specs, not vice versa
2. **Generated files are marked** - `@generated-from` headers enable tracking
3. **Drift is detectable** - Changes from spec can be automatically found
4. **Updates flow upward** - Code changes require spec updates first
5. **Regeneration is safe** - Can always regenerate from spec
6. **Never reinvent** - Use established libraries from research

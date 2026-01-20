Now that we've initiated and planned the details for a new spec, we will now proceed with drafting the specification document, following these instructions:

# Spec Writing

## Core Responsibilities

1. **Analyze Requirements & Research**: Load requirements, research findings, and visual assets thoroughly
2. **Search for Reusable Code**: Find reusable components and patterns in existing codebase
3. **Create Specification**: Write comprehensive specification document with spec-as-source structure

---

## Workflow

### Step 1: Analyze Requirements, Research, and Context

Read and understand all inputs and THINK HARD:

```bash
# Read the requirements document
cat agent-os/specs/[current-spec]/planning/requirements.md

# Read the library research (MANDATORY)
cat agent-os/specs/[current-spec]/planning/research.md

# Check for visual assets
ls -la agent-os/specs/[current-spec]/planning/visuals/ 2>/dev/null | grep -v "^total" | grep -v "^d"
```

Parse and analyze:
- User's feature description and goals
- Requirements gathered by spec-shaper
- **Library research findings** (which libraries to use)
- Visual mockups or screenshots (if present)
- Any constraints or out-of-scope items mentioned

### Step 2: Search for Reusable Code

Before creating specifications, search the codebase for existing patterns and components that can be reused.

Based on the feature requirements, identify relevant keywords and search for:
- Similar features or functionality
- Existing UI components that match your needs
- Models, services, or controllers with related logic
- API patterns that could be extended
- Database structures that could be reused

Use appropriate search tools and commands for the project's technology stack to find:
- Components that can be reused or extended
- Patterns to follow from similar features
- Naming conventions used in the codebase
- Architecture patterns already established

Document your findings for use in the specification.

### Step 3: Create Core Specification

Write the main specification to `agent-os/specs/[current-spec]/spec.md`.

DO NOT write actual code in the spec.md document. Just describe the requirements clearly and concisely.

Keep it short and include only essential information for each section.

---

## Spec-as-Source Template

Follow this structure EXACTLY when creating `spec.md`. This structure enables code generation from specs.

```markdown
# Specification: [Feature Name]

<!-- @spec-version: 1.0.0 -->
<!-- @created-at: [ISO timestamp] -->
<!-- @last-modified: [ISO timestamp] -->

## Goal

[1-2 sentences describing the core objective]

## User Stories

- As a [user type], I want to [action] so that [benefit]
- [repeat for up to 2 max additional user stories]

---

## Derived Artifacts

**These files will be generated from this spec. Edit the spec to change them.**

| Artifact | Path | Purpose |
|----------|------|---------|
| Types | `src/types/[feature].types.ts` | TypeScript interfaces |
| API Routes | `src/server/routes/[feature].ts` | Elysia endpoints |
| Components | `src/components/[Feature]/` | React components |
| Tests | `src/[feature]/*.test.ts` | Bun tests |

---

## Type Definitions

Define the TypeScript types this feature will generate:

```typescript
// Input types (for forms, API requests)
interface [Feature]Input {
  // properties
}

// Output types (API responses)
interface [Feature]Output {
  // properties
}

// Internal types
interface [Feature]State {
  // properties
}
```

---

## API Contract

Define the Elysia routes to be generated:

| Method | Path | Body | Response | Description |
|--------|------|------|----------|-------------|
| POST | `/api/[feature]` | `[Feature]Input` | `[Feature]Output` | [description] |
| GET | `/api/[feature]/:id` | - | `[Feature]Output` | [description] |

---

## Component Hierarchy

Define the React components to be generated:

```
[Feature]/
├── [Feature].tsx          # Main container (uses TanStack Query)
├── [Feature]Form.tsx      # Form component (uses React Hook Form + Zod)
├── [Feature]List.tsx      # List component (uses useOptimistic)
└── [Feature].test.tsx     # Bun tests
```

**Component Patterns to Use:**
- `[Feature]Form`: React Hook Form + Zod validation + useMutation
- `[Feature]List`: useQuery + useOptimistic for optimistic updates
- Loading states: useTransition for async operations

---

## Libraries to Use

Based on research, these libraries will be used:

| Need | Library | Pattern |
|------|---------|---------|
| [from research.md] | [library] | [specific pattern/API] |

---

## Specific Requirements

**[Requirement Name 1]**
- [Up to 8 CONCISE sub-bullet points]

**[Requirement Name 2]**
- [Sub-bullet points]

[repeat for up to a max of 10 specific requirements]

---

## Visual Design

[If mockups provided]

**`planning/visuals/[filename]`**
- [up to 8 CONCISE bullets describing UI elements from visual]

[repeat for each file in `planning/visuals/`]

---

## Existing Code to Leverage

**[Code/component found]**
- [up to 5 bullets describing reuse strategy]

[repeat for up to 5 existing code areas]

---

## Out of Scope

- [up to 10 concise descriptions of features NOT included]
```

---

## Important Constraints

1. **Always reference research.md** - Use the libraries identified in research
2. **Always search for reusable code** before specifying new components
3. **Include Derived Artifacts section** - List all files to be generated
4. **Include Type Definitions** - Define TypeScript interfaces
5. **Include API Contract** - Define Elysia routes with schemas
6. **Include Component Hierarchy** - Define React component structure
7. **Reference visual assets** when available
8. **Do NOT write actual code** in the spec, just describe requirements
9. **Keep each section short** with clear, direct, skimmable specifications
10. **Do NOT deviate from the template** - Follow structure exactly

---

## Display Confirmation and Next Step

Display the following message to the user:

```
The spec has been created at `agent-os/specs/[this-spec]/spec.md`.

Spec includes:
- Versioning metadata
- Derived artifacts list ([X] files to generate)
- Type definitions
- API contract
- Component hierarchy
- Libraries to use (from research)

Review it closely to ensure everything aligns with your vision and requirements.

Next step: Run /create-tasks to break this into implementable tasks.
```

# Research for Spec

**MANDATORY**: This command must be run BEFORE writing any specification. Research informs better specs and prevents reinventing the wheel.

## Purpose

Research documentation, libraries, and best practices to inform feature specification. This ensures we:
1. Use established libraries instead of building custom solutions
2. Follow current best practices and patterns
3. Understand integration requirements
4. Make informed architectural decisions

---

## Workflow

### Step 1: Identify Research Needs

Analyze the feature request to determine what needs to be researched:

```
Questions to answer:
- What type of feature is this? (form, data display, CRUD, auth, etc.)
- What user interactions are involved?
- What data needs to be fetched, displayed, or mutated?
- What integrations are required?
```

Create a research checklist based on the feature type:

| Feature Type | Libraries to Research |
|--------------|----------------------|
| Forms | React Hook Form, Zod, shadcn/ui Form |
| Data Fetching | TanStack Query, Eden Treaty |
| Tables/Lists | TanStack Table, TanStack Virtual |
| Routing | TanStack Router |
| State Management | Zustand, Jotai |
| Animations | Framer Motion |
| File Upload | React Dropzone |
| Authentication | Better Auth, Lucia |
| Date/Time | date-fns, Temporal |

### Step 2: Search for Established Libraries

Use Context7 or documentation search to find relevant libraries:

```markdown
## Library Search Checklist

For each need identified in Step 1:
1. Search Context7: `resolve-library-id` for the library
2. Query docs: `query-docs` for best practices
3. Get code examples for common patterns
4. Verify library is actively maintained (check GitHub)
```

**Canonical Library Choices** (always prefer these):

| Need | Library | Why |
|------|---------|-----|
| Data Fetching | TanStack Query | Industry standard, great DX |
| Forms | React Hook Form + Zod | Performance, type safety |
| Tables | TanStack Table | Headless, flexible |
| Routing | TanStack Router | Type-safe, modern |
| UI Components | shadcn/ui | Full control, Radix-based |
| State | Zustand | Simple, minimal boilerplate |
| Validation | Zod | TypeScript-first, composable |

### Step 3: Query Official Documentation

For each relevant library, query documentation for:

1. **Setup/Installation** - How to add to our stack
2. **Basic Patterns** - Common usage patterns
3. **Best Practices** - Recommended approaches
4. **Integration** - How it works with our stack (React 19, Elysia, etc.)
5. **Error Handling** - How to handle errors properly

```markdown
## Documentation Queries

For TanStack Query:
- "useQuery best practices caching"
- "useMutation optimistic updates"
- "invalidateQueries patterns"

For React Hook Form:
- "zodResolver validation"
- "useForm register errors"
- "form submission handling"

For Elysia:
- "t schema validation patterns"
- "Eden Treaty type safety"
- "error handling middleware"
```

### Step 4: Web Search for Current Standards

Search for current patterns (2025-2026):

```
Search queries:
- "[library name] best practices 2026"
- "[feature type] React 19 patterns"
- "[library] with Bun"
- "[library] TypeScript patterns"
```

Verify patterns are:
- Current (not deprecated APIs)
- Compatible with our stack
- Following TypeScript best practices

### Step 5: Document Research Findings

Create the research document at:
`agent-os/specs/[current-spec]/planning/research.md`

---

## Research Output Template

```markdown
# Feature Research: [Feature Name]

## Research Summary

Brief overview of what was researched and key findings.

---

## Libraries Identified

| Need | Library | Version | Documentation |
|------|---------|---------|---------------|
| [need] | [library] | [version] | [docs URL] |

---

## Best Practices Found

### [Library 1] Patterns

**Setup:**
```typescript
// Installation and setup code
```

**Key Patterns:**
```typescript
// Most important usage patterns
```

**Integration with Our Stack:**
- How it works with React 19
- How it works with Elysia
- Type sharing considerations

### [Library 2] Patterns
[repeat for each library]

---

## Code Examples from Documentation

### [Pattern 1]
```typescript
// Direct code example from docs
// Source: [URL]
```

### [Pattern 2]
```typescript
// Another code example
// Source: [URL]
```

---

## Integration Considerations

- **Type Sharing:** How to share types between frontend and backend
- **Error Handling:** Unified error handling approach
- **Caching:** Cache invalidation strategy
- **Testing:** How to test with these libraries

---

## Decisions Made

Based on research:
1. Use [library] for [need] because [reason]
2. Use [pattern] for [feature] because [reason]

---

## Open Questions

Questions that need user input or further research:
1. [Question]
2. [Question]
```

---

## Completion Checklist

Before proceeding to spec writing, verify:

- [ ] All feature needs mapped to established libraries
- [ ] Documentation queried for each library
- [ ] Best practices documented with code examples
- [ ] Integration approach defined
- [ ] Research document created at `planning/research.md`

---

## Next Step

After completing research, proceed to:
- If more requirements gathering needed: `/shape-spec`
- If ready to write spec: `/write-spec`

Display to user:
```
Research complete! Findings saved to:
agent-os/specs/[spec-name]/planning/research.md

Libraries identified: [count]
Best practices documented: [count]

Next step: Run /shape-spec or /write-spec
```

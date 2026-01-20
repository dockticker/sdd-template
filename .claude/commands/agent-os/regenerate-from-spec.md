---
description: Regenerate all code from a spec. Use when spec changes. Spec-as-source workflow.
---

# Regenerate from Spec

Regenerate all derived code artifacts when a specification is modified.

Follow: `agent-os/commands/regenerate-from-spec/regenerate-from-spec.md`

## Quick Reference

1. Read spec and extract Derived Artifacts list
2. Regenerate each artifact with `@generated-from` header
3. Update spec version
4. Validate generation

All generated files include:
```typescript
/**
 * @generated-from agent-os/specs/[spec]/spec.md
 * @spec-version [version]
 * @do-not-edit Modify the spec and regenerate
 */
```

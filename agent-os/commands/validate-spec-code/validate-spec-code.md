# Validate Spec-Code Alignment

**Spec-as-Source**: Detect drift between specifications and generated code.

## Purpose

Validate that all generated code matches its source specification:
1. Detect manual edits to generated files (drift)
2. Find missing artifacts that should exist
3. Ensure code implements spec requirements
4. Recommend regeneration when drift is detected

---

## Workflow

### Step 1: Load Spec and Artifacts

Read the specification:

```bash
cat agent-os/specs/[spec-name]/spec.md
```

Extract:
- Spec version from metadata
- Derived Artifacts list
- Type Definitions
- API Contract

### Step 2: Check Each Derived Artifact

For each artifact in the "Derived Artifacts" table:

#### 2.1 Check File Exists

```bash
ls -la [artifact-path]
```

Status: `[EXISTS]` or `[MISSING]`

#### 2.2 Check @generated-from Header

Read the file and verify header:

```typescript
/**
 * @generated-from agent-os/specs/[spec-name]/spec.md
 * @spec-version [version]
 * @do-not-edit Modify the spec and regenerate instead
 */
```

If header missing or different spec: `[DRIFT]`

#### 2.3 Compare Spec Version

Compare `@spec-version` in file with current spec version:
- Same version: `[SYNCED]`
- Different version: `[OUTDATED]`
- No header: `[UNTRACKED]`

### Step 3: Validate Implementation

For each artifact, check implementation matches spec:

**Types:**
- All interfaces from Type Definitions exist
- Properties match spec

**API Routes:**
- All routes from API Contract exist
- Methods match (POST, GET, etc.)
- Paths match

**Components:**
- Component hierarchy matches
- Uses specified libraries

### Step 4: Generate Report

Create validation report:

```markdown
# Spec-Code Validation Report

**Spec:** [spec-name]
**Spec Version:** 1.0.0
**Validated At:** [timestamp]

## Artifact Status

| Artifact | Path | Status | Notes |
|----------|------|--------|-------|
| Types | `src/types/users.types.ts` | SYNCED | v1.0.0 |
| API Routes | `src/server/routes/users.ts` | DRIFT | Manual edits detected |
| Components | `src/components/Users/` | MISSING | Not yet generated |

## Summary

- **SYNCED:** 2 files
- **DRIFT:** 1 file
- **MISSING:** 1 file
- **OUTDATED:** 0 files

## Recommendations

1. **DRIFT detected in `src/server/routes/users.ts`**
   - Manual edits found that don't match spec
   - Run `/regenerate-from-spec` to sync
   - Or update spec to match intended changes

2. **MISSING `src/components/Users/`**
   - Run `/regenerate-from-spec` to generate
```

---

## Status Definitions

| Status | Meaning | Action |
|--------|---------|--------|
| `SYNCED` | File matches spec | None needed |
| `DRIFT` | Manual edits detected | Regenerate or update spec |
| `MISSING` | File doesn't exist | Generate with /regenerate-from-spec |
| `OUTDATED` | Spec version mismatch | Regenerate to update |
| `UNTRACKED` | No @generated-from header | May be manual file |

---

## Drift Detection Methods

### Method 1: Header Check
- Missing `@generated-from` header = drift or manual file
- Wrong spec path in header = wrong source
- Version mismatch = outdated

### Method 2: Content Validation
- Types don't match spec's Type Definitions
- Routes don't match spec's API Contract
- Missing required patterns from spec

### Method 3: Modification Time
- File modified after last regeneration
- Git history shows manual commits

---

## Output

```
Spec-Code Validation: [spec-name]

Spec Version: 1.0.0
Last Generated: 2026-01-15T10:30:00Z

Artifact Status:
  [SYNCED]   src/types/users.types.ts
  [DRIFT]    src/server/routes/users.ts ← Manual edits detected
  [MISSING]  src/components/Users/

Summary: 1 synced, 1 drift, 1 missing

⚠️  DRIFT DETECTED

Files with manual edits will be overwritten on regeneration.
To preserve changes:
1. Update the spec to include your changes
2. Run /regenerate-from-spec

Run /regenerate-from-spec to sync all files.
```

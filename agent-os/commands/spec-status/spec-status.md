# Spec Status

**Spec-as-Source**: Show synchronization status for all specs in the project.

## Purpose

Provide a quick overview of all specs and their code synchronization status:
1. List all specs in the project
2. Show sync status for each
3. Identify specs needing attention
4. Recommend actions

---

## Workflow

### Step 1: Find All Specs

```bash
# List all spec directories
ls -d agent-os/specs/*/
```

### Step 2: Check Each Spec

For each spec found:

1. Read `spec.md` metadata
2. Extract spec version
3. List derived artifacts
4. Check sync status of each artifact

### Step 3: Generate Status Report

```
╔══════════════════════════════════════════════════════════════╗
║                    SPEC STATUS OVERVIEW                       ║
╚══════════════════════════════════════════════════════════════╝

Specs Found: 3
Last Check: 2026-01-19T15:30:00Z

┌─────────────────────────────────────────────────────────────┐
│ 2026-01-15-user-authentication                               │
├─────────────────────────────────────────────────────────────┤
│ Version: 1.2.0                                               │
│ Status:  ✅ SYNCED                                           │
│ Files:   4/4 synced                                          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 2026-01-18-user-profile                                      │
├─────────────────────────────────────────────────────────────┤
│ Version: 1.0.0                                               │
│ Status:  ⚠️  DRIFT                                           │
│ Files:   2/4 synced, 1 drift, 1 missing                      │
│ Action:  Run /regenerate-from-spec 2026-01-18-user-profile   │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ 2026-01-19-dashboard                                         │
├─────────────────────────────────────────────────────────────┤
│ Version: 1.0.0                                               │
│ Status:  🆕 NEW (not yet generated)                          │
│ Files:   0/3 generated                                       │
│ Action:  Run /regenerate-from-spec 2026-01-19-dashboard      │
└─────────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════════
SUMMARY
═══════════════════════════════════════════════════════════════

Total Specs: 3
  ✅ Synced:  1
  ⚠️  Drift:   1
  🆕 New:     1

Recommended Actions:
1. /regenerate-from-spec 2026-01-18-user-profile
2. /regenerate-from-spec 2026-01-19-dashboard
```

---

## Status Icons

| Icon | Status | Meaning |
|------|--------|---------|
| ✅ | SYNCED | All derived artifacts match spec |
| ⚠️ | DRIFT | Some files have manual edits |
| 🆕 | NEW | Spec exists but code not generated |
| ❌ | ERROR | Spec has issues (missing sections, invalid format) |
| 🔄 | OUTDATED | Code is from older spec version |

---

## Detailed View

For detailed view of a specific spec:

```
/spec-status [spec-name]
```

Output:

```
╔══════════════════════════════════════════════════════════════╗
║ SPEC DETAIL: 2026-01-18-user-profile                         ║
╚══════════════════════════════════════════════════════════════╝

Spec Version: 1.0.0
Created: 2026-01-18T09:00:00Z
Last Modified: 2026-01-18T14:30:00Z

DERIVED ARTIFACTS:
┌────────────────────────────────────────────────────┬────────┐
│ Path                                               │ Status │
├────────────────────────────────────────────────────┼────────┤
│ src/types/user-profile.types.ts                    │ ✅     │
│ src/server/routes/user-profile.ts                  │ ⚠️     │
│ src/components/UserProfile/UserProfile.tsx         │ ✅     │
│ src/components/UserProfile/UserProfileForm.tsx     │ 🆕     │
└────────────────────────────────────────────────────┴────────┘

DRIFT DETAILS:
• src/server/routes/user-profile.ts
  - Line 45: Manual edit adding extra validation
  - Line 67: Custom error handling not in spec

RECOMMENDATIONS:
1. To keep manual changes: Update spec with new validation/error handling
2. To discard changes: Run /regenerate-from-spec 2026-01-18-user-profile

MISSING FILES:
• src/components/UserProfile/UserProfileForm.tsx
  - Listed in spec but not yet generated
  - Run /regenerate-from-spec to create
```

---

## Quick Commands

```bash
# Show all spec statuses
/spec-status

# Show specific spec
/spec-status [spec-name]

# Show only specs with issues
/spec-status --issues

# Regenerate all drifted specs
/spec-status --fix-all
```

---

## Integration with Workflow

After any code changes:
1. Run `/spec-status` to check sync
2. If drift detected, decide:
   - Update spec to match changes, then regenerate
   - Or regenerate to discard changes

Before commits:
1. Run `/spec-status` to ensure sync
2. All specs should be ✅ SYNCED
3. If drift exists, resolve before committing

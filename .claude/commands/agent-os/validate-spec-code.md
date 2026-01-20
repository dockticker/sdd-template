---
description: Validate code matches its source spec. Detect drift from manual edits.
---

# Validate Spec-Code

Check that generated code matches its source specification.

Follow: `agent-os/commands/validate-spec-code/validate-spec-code.md`

## Status Types

| Status | Meaning |
|--------|---------|
| SYNCED | Code matches spec |
| DRIFT | Manual edits detected |
| MISSING | File not generated |
| OUTDATED | Old spec version |

## Usage

Run after any code changes to detect drift.
If drift detected: update spec and regenerate.

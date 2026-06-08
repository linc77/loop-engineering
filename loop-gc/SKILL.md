---
name: loop-gc
description: Use for periodic cleanup of loop-engineering harness state, including stale docs, fixed-but-open issues, obsolete verification records, duplicate goals, dead tests, unused scripts, and outdated skill rules.
argument-hint: "<repository or skill system>"
---

# Loop GC

Use this skill to keep the harness clean enough for future agents.

## Output

```text
Sweep target:
Stale docs:
Fixed open issues:
Obsolete verification:
Duplicate goals:
Dead tests:
Unused scripts:
Outdated skill rules:
Action:
Verification:
Record:
```

## Sweep

Inspect only the smallest relevant scope:

- `AGENTS.md`
- `README.md`
- `docs/README.md`
- `docs/loop/README.md`
- `docs/loop/goals/`
- `docs/loop/issues/`
- `docs/loop/verification/`
- scripts and test commands
- skill files when cleaning the skill system

## Rules

- Do not delete evidence needed for audit history.
- Keep `docs/loop/README.md` aligned with active, recent completed, and archived loop records.
- Prefer marking obsolete records over removing them.
- Close fixed issues only when verification evidence exists.
- Preserve unrelated user changes.
- Every cleanup action needs verification.

## Record

Write the cleanup result to `docs/loop/verification/<slug>-gc.md` or the relevant skill-system record.

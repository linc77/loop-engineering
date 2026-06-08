---
name: loop-probe-oracle
description: Use when a loop-engineering goal needs real feedback, a baseline, and a pass/fail oracle before implementation or before accepting a fix.
argument-hint: "<goal or gap>"
---

# Loop Probe Oracle

Use this skill to design feedback that can prove or disprove success.

## Output

```text
Target:
Probe:
Oracle:
Baseline:
Failure evidence:
Pass evidence:
Record:
If probe passes before implementation:
```

## Rules

- The oracle must be decidable from the probe output.
- AI agreement is not feedback.
- Baseline comes before implementation.
- Prefer the narrowest probe that can fail for the target behavior.

## Probe Types

Use the strongest available external signal:

- test command
- build or typecheck command
- Browser live check for web, localhost, or in-app browser targets
- Computer Use live check for desktop apps, native UI, Tauri apps, or OS-level workflows
- UI action with screenshot, visible state, console/network/log evidence, or screen recording when available
- API request and response
- log query
- database or file assertion
- eval case
- named human review question with artifact

## Failure Handling

If the probe passes before implementation, do not code. Decide whether the issue is already fixed or the oracle is too weak.

If the probe cannot run, create the missing harness: test, fixture, seed data, script, log capture, UI checklist, or issue record.

For UI bugs, code inspection is not enough. Use Browser or Computer live check when the relevant tool is available, and record the observed screen state or screenshot path.

## Record

Name the repo-local evidence target, usually:

- `docs/loop/issues/<slug>.md`
- `docs/loop/verification/<slug>.md`

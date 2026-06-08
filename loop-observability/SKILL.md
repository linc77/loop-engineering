---
name: loop-observability
description: Use after or during a loop-engineering goal to record bottlenecks, failed probes, repeated blockers, human review points, slow commands, and suggested harness upgrades.
argument-hint: "<goal or run>"
---

# Loop Observability

Use this skill to make the skill system learn from execution.

## Output

```text
Goal:
Duration:
Turns:
Failed probes:
Repeated blockers:
Human review points:
Slow commands:
Root cause category:
Harness upgrade suggested:
Record:
```

## Categories

Use one or more:

- unclear objective
- missing probe
- weak oracle
- missing baseline
- implementation failure
- verification failure
- UI evidence missing
- handoff failure
- stale docs
- external blocker
- human judgment needed
- tool/runtime limitation

## Rules

- Record observations from evidence, not vibes.
- Repeated failures should become tests, scripts, docs, issue records, or skill rules.
- Human review points must include exact question and artifact.
- Do not turn observability into a long narrative.

## Record

Use repo-local records when inside a project:

- `docs/loop/verification/<slug>-observability.md`
- `docs/loop/issues/<slug>.md` when a bottleneck needs follow-up

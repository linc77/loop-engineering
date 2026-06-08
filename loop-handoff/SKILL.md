---
name: loop-handoff
description: Use when verifying that a future or fresh agent can continue a loop-engineering goal from repo-local files without chat memory.
argument-hint: "<goal or repository>"
---

# Loop Handoff

Use this skill to test continuity. A loop is not agent-first if the next agent needs chat memory to continue.

## Output

```text
Handoff target:
Fresh-agent input:
Scorecard:
Pass/fail:
Evidence:
Gap found:
Next loop:
```

## Scorecard

A fresh agent must identify from repo-local files:

- objective
- current status
- active gaps
- verification commands
- evidence locations
- next action
- stop conditions

## Rules

- Do not include chat history in the fresh-agent prompt.
- Require file or command-output citations for claims.
- Fail if the agent relies on memory, guesses state, omits evidence, or cannot name the next action.
- If subagents are unavailable, emulate by reading only repo files and record the limitation.

## Record

Write or update `docs/loop/verification/<slug>-handoff.md` with probe, oracle, observed result, gaps, and next loop.

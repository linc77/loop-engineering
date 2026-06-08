---
name: loop-multi-agent
description: Use when a loop-engineering goal needs separated agent roles for building, probing, reviewing, handoff, observability, or cleanup instead of one agent owning success.
argument-hint: "<goal or loop>"
---

# Loop Multi Agent

Use this skill to design role separation. More agents are useful only when they create independent feedback or separate write and verify power.

## Output

```text
Need multi-agent:
Reason:
Agents:
Write scopes:
Feedback sources:
Expected outputs:
Coordination rule:
Fallback if subagents are unavailable:
```

## Roles

- Orchestrator: owns loop design, goal file, role assignment, and stop rules
- Builder: changes code, docs, scripts, tests, or fixtures
- Probe Runner: runs external probes and records raw evidence
- Critic: checks whether probe output supports the oracle
- Handoff Agent: tests whether a fresh agent can continue from repo-local records
- Observer: records metrics, blockers, and bottlenecks
- GC Agent: cleans stale harness state

## Rules

- Builder cannot own the final oracle.
- A second agent is not feedback unless it runs a probe or answers a named review question.
- Keep write scopes separate.
- Use one agent when the task is small and the probe is deterministic.
- Use actual subagents only when the user authorizes multi-agent/subagent work or current tool policy permits it. Otherwise emulate roles sequentially and record the limitation.

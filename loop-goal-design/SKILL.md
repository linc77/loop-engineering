---
name: loop-goal-design
description: Use when converting a user objective, bugfix, feature request, or loop-engineering task into a repo-local goal file and short /goal command before implementation.
argument-hint: "<objective>"
---

# Loop Goal Design

Use this skill to turn an objective into a repo-local goal that `/goal` can execute.

## Output

Create or update `docs/loop/goals/<slug>.md`, then start or propose a short `/goal` command that points at that file.

## Rule

Do not put long instructions in the `/goal` command. Put the loop contract, probes, oracle, stop conditions, and records in the goal file.

## Steps

### 1. Inspect

Read the smallest useful context:

- `AGENTS.md`
- `README.md`
- `docs/README.md`
- existing `docs/loop/goals/`
- existing `docs/loop/issues/`
- existing `docs/loop/verification/`
- package scripts, test scripts, CI, or verify commands

If `docs/loop/goals/` does not exist, create it.

### 2. Write The Goal Contract

The goal file must include:

```text
Objective:
Harness level:
Goal mode:
Agents:
Actuator:
Environment:
Probe:
Oracle:
Baseline:
Adjustment rule:
Record:
Stop:
```

Requirements:

- `Objective` is one sentence.
- `Goal mode` is `/goal` unless the user explicitly asked for read-only or one-turn work.
- `Probe` names commands, tests, UI actions, API calls, logs, files, evals, or a named human review.
- `Oracle` can be decided from probe output.
- `Baseline` says what to run or inspect before implementation.
- `Record` names repo-local evidence files, usually `docs/loop/verification/<slug>.md` and `docs/loop/issues/<slug>.md`.
- `Stop` distinguishes verified success, repeated blocker, and human judgment.

### 3. Start Or Propose Goal

Use a short command:

```text
/goal <objective>. Follow docs/loop/goals/<slug>.md. Continue until the oracle passes, a blocker repeats, or human judgment is required.
```

If goal tooling is unavailable, continue as a local loop and state that limitation.

### 4. Guardrails

- Do not implement before the baseline probe is defined.
- Do not let Builder own the final success decision.
- Do not use AI agreement as feedback.
- Preserve unrelated user changes.
- Keep the goal file concise.

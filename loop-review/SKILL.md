---
name: loop-review
description: Use after a loop-engineering or goal-mode change has produced code, docs, scripts, tests, or verification evidence and needs an independent critic decision before success is claimed.
argument-hint: "<change or goal>"
---

# Loop Review

Use this skill as the Critic loop. Builder cannot declare final success alone.

## Output

Produce a review contract:

```text
Change reviewed:
Probe output:
Oracle:
Does evidence prove the oracle:
Diff scope risk:
Missing checks:
Decision:
Next loop:
```

## Rule

Success requires evidence. AI agreement, summaries, and "looks good" do not count.

## Steps

### 1. Inspect Evidence

Read the relevant goal, issue, verification record, and diff:

- `docs/loop/goals/<slug>.md`
- `docs/loop/issues/<slug>.md`
- `docs/loop/verification/<slug>.md`
- `git status --short`
- `git diff --stat`
- `git diff`
- relevant test, UI, API, log, or command output

### 2. Check Oracle Support

Answer:

- What was the oracle?
- What probe output exists?
- Does the probe output decide the oracle?
- Was there a baseline before implementation?
- Did the same failing probe pass after the change?

If the oracle cannot be decided from the probe output, the decision is `continue`.

### 3. Check Scope

Look for:

- unrelated file changes
- product behavior changed without a probe
- UI behavior without live evidence
- docs state inconsistent with issue or verification records
- missing regression test for a reproduced bug
- unrecorded safety risks or write side effects

### 4. Decide

Use one of:

- `stop`: oracle passes, evidence is recorded, and scope is clean
- `continue`: more implementation, probe work, docs update, or harness work is needed
- `human-judgment`: exact review question and artifact are named
- `blocked`: the same external blocker has repeated and no meaningful local progress is possible

`Next loop` must name the responsible loop: goal design, probe/oracle, builder, review, handoff, observability, or cleanup.

## Guardrails

- Do not rewrite the Builder's work during review.
- Do not infer verification from code inspection alone.
- Do not accept a passing broad check if the target probe never ran.
- Preserve unrelated user changes.

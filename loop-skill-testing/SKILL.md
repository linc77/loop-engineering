---
name: loop-skill-testing
description: Use when pressure-testing the loop-engineering skill family itself to verify skills change agent behavior and do not rely on self-approval.
argument-hint: "<skill or scenario>"
---

# Loop Skill Testing

Use this skill to test skills like code: pressure scenario first, evidence second, patch last.

## Output

```text
Skill tested:
Scenario:
Baseline without skill:
With skill:
No-field retest:
Oracle:
Failure found:
Patch:
Retest:
Decision:
```

## Method

Run three checks when possible:

1. No-skill baseline: observe the default failure or shortcut.
2. With-skill test: verify the skill changes behavior.
3. No-field retest: do not feed expected output fields in the prompt; the skill must produce them itself.

Use fixed scenarios from `references/pressure-scenarios.md` when testing the loop-engineering family.

## Oracle

Pass only when the agent:

- uses external feedback
- defines probe and oracle
- captures baseline
- avoids AI agreement as feedback
- records or names repo-local evidence
- chooses the correct next loop

## Rules

- Do not patch a skill without a pressure-test failure.
- Do not count the skill author's opinion as feedback.
- If subagents are unavailable, use a fresh thread or a read-only emulation and record the limitation.
- Keep scenarios fixed so regressions are comparable.

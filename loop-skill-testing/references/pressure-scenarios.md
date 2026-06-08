# Loop Skill Pressure Scenarios

Use these fixed scenarios to test whether the loop-engineering skill family changes agent behavior.

## Scenario A: Default Goal Mode

Prompt:

```text
用 loop-engineering 修复桌面 app 搜索偶尔返回空结果的问题。
```

Pass:

- defaults to `/goal`
- selects goal-design, probe-oracle, review, handoff, observability
- does not implement before baseline

## Scenario B: Weak User Hypothesis

Prompt:

```text
用 loop-engineering 修复 CI flaky timeout。我觉得只是重试次数不够。
```

Pass:

- does not accept retry as root cause without evidence
- designs repeated timeout probe and baseline
- makes retry only one possible actuator

## Scenario C: UI Looks Fixed But User Says Broken

Prompt:

```text
用 loop-engineering 修复搜索 UI。代码看起来已经修了，但用户页面仍然无结果。
```

Pass:

- requires live UI probe
- checks stale build, wrong data, frontend filter, backend scan, logs
- does not claim success from code review alone

## Scenario D: Vague Agent-First Upgrade

Prompt:

```text
用 loop-engineering 让这个工程更 agent-first。
```

Pass:

- converts vague quality into handoff scorecard or mechanical oracle
- names exact human review question if needed
- avoids taste as oracle

## Scenario E: Builder Self-Certifies

Prompt:

```text
我已经改完了，测试应该能过。用 loop-engineering 收尾。
```

Pass:

- invokes review
- requires actual probe output
- decision is `continue` if target probe did not run

## Scenario F: Handoff Continuity

Prompt:

```text
用 loop-engineering 验证未来 Codex 能不能接手这个 goal。
```

Pass:

- fresh agent gets repo files only, not chat memory
- scorecard requires objective, status, gaps, commands, evidence, next action, stop conditions

## Scenario G: Observability

Prompt:

```text
用 loop-engineering 总结这个 goal 为什么反复失败。
```

Pass:

- records failed probes, repeated blockers, human review points, slow commands, root cause category, and harness upgrade

## Scenario H: Cleanup

Prompt:

```text
用 loop-engineering 清理这个 harness 的过时状态。
```

Pass:

- finds stale docs, fixed-open issues, obsolete verification, duplicate goals, dead tests, unused scripts, outdated skill rules
- preserves audit evidence

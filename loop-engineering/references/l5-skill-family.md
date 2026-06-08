# L5 Skill Family Design

Use this reference when designing the loop-engineering skill system itself, not when solving an ordinary project task.

## Objective

Make `Use loop-engineering <objective>` mean:

```text
design the loop -> use /goal -> execute -> verify -> review -> record -> handoff -> observe -> clean up
```

The user should not need to say `/goal`, name sub-skills, or describe the loop mechanics.

## L5 Definition

The skill system reaches L5 when it reliably creates these loops:

- intake loop: convert user intent into a goal contract
- build loop: make the smallest actuator change
- probe loop: run external feedback
- review loop: prevent Builder from declaring success alone
- handoff loop: prove a fresh agent can continue from repo-local records
- observability loop: record bottlenecks, repeated failures, and human interventions
- cleanup loop: remove stale docs, old issues, dead tests, and obsolete skill rules

## Skill Family

### loop-engineering

Router and default user entrypoint.

Trigger:

- user says `Use loop-engineering <objective>`
- user wants goal-driven feature work, bugfix work, harness work, or agent autonomy

Responsibility:

- choose `/goal` mode by default
- select child skills
- keep the top-level loop contract coherent
- stop only on verified success, repeated blocker, or named human judgment

### loop-goal-design

Turns a user objective into a repo-local goal.

Responsibility:

- write `docs/loop/goals/<slug>.md`
- define objective, scope, harness level, actuator, probe, oracle, baseline, record, stop
- create a short `/goal` command that points at repo-local files

Status: implemented as `loop-goal-design`.

### loop-probe-oracle

Designs real feedback.

Responsibility:

- choose command, test, UI, API, log, DB, file, eval, or human-review probe
- make the oracle decidable from probe output
- require baseline before implementation
- reject AI agreement as feedback

Status: implemented as `loop-probe-oracle`.

### loop-multi-agent

Designs role separation.

Responsibility:

- decide whether actual subagents are needed
- assign role, write scope, feedback source, and expected output
- ensure Builder does not own the final oracle

Use actual subagents only when the user explicitly authorizes multi-agent or subagent work, or when the current tool policy permits it. Otherwise emulate roles sequentially and record the limitation.

Status: implemented as `loop-multi-agent`.

### loop-review

Critic loop for completed changes.

Responsibility:

- check whether probe output supports the oracle
- inspect diff scope
- check missing tests, UI evidence, and docs state
- decide continue, stop, or ask human

Status: implemented as `loop-review`.

### loop-handoff

Fresh-agent continuity test.

Responsibility:

- ask a fresh agent to continue from repo files only
- require evidence citations for objective, status, gaps, commands, record paths, and next step
- fail if it relies on chat memory

Status: implemented as `loop-handoff`.

### loop-observability

Records system performance.

Responsibility:

- record task duration, turns, failed probes, repeated blockers, human review points, slow commands, and root cause categories
- identify bottlenecks that should become scripts, tests, docs, or skill rules

Status: implemented as `loop-observability`.

### loop-gc

Periodic cleanup.

Responsibility:

- find stale docs, fixed-but-open issues, obsolete verification records, duplicate goals, dead tests, unused scripts, and outdated skill rules
- propose or perform scoped cleanup with verification

Status: implemented as `loop-gc`.

### loop-skill-testing

Pressure-tests the skill family.

Responsibility:

- run no-skill baseline, with-skill test, and no-field-prompt retest
- use fixed pressure scenarios
- patch only failures proven by pressure tests

Status: implemented as `loop-skill-testing`.

## Agent Roles

Use these logical roles inside long goals:

- Orchestrator: owns loop design, goal file, role assignment, and stop rules
- Builder: changes code/docs/scripts/tests; never declares final success alone
- Probe Runner: runs external probes and captures raw evidence
- Critic: checks oracle support and diff scope
- Handoff Agent: verifies fresh-agent continuity
- Observer: records metrics and bottlenecks
- GC Agent: cleans stale harness state

## Execution Topology

```text
User objective
  -> loop-engineering
  -> loop-goal-design
  -> /goal
  -> Builder
  -> Probe Runner
  -> Critic
  -> Record evidence
  -> Handoff Agent
  -> Observer
  -> GC Agent when needed
```

Failures return to the smallest responsible loop:

- unclear objective -> goal design
- no real feedback -> probe/oracle
- implementation failed -> builder
- evidence does not prove success -> critic
- future agent cannot continue -> handoff
- repeated blocker -> observability
- stale state -> cleanup

## Contracts

### Goal Contract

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

### Review Contract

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

### Handoff Scorecard

```text
Can a fresh agent identify:
- objective
- current status
- active gaps
- verification commands
- evidence locations
- next action
- stop conditions
Pass/fail:
Evidence:
```

### Observability Record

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
```

### Cleanup Sweep

```text
Stale docs:
Fixed open issues:
Obsolete verification:
Duplicate goals:
Dead tests:
Unused scripts:
Outdated skill rules:
Action:
Verification:
```

## Split Gates

Do not create a child skill just because a section is long. Split only when at least one is true:

- the topic is invoked independently in real work
- pressure tests show agents skip or misuse that section
- the child skill has a distinct trigger and output contract
- the logic is too detailed for the router skill

Next refinement candidates:

1. pressure-test cross-skill routing
2. add templates only after repeated manual record duplication
3. split references only when pressure tests show context bloat
4. add scripts only for deterministic repeated checks

## L5 Oracle

The skill system is L5 only when all are true:

- `Use loop-engineering <objective>` starts goal-mode by default
- repo-local goal file is created or updated
- probe and oracle are defined before implementation
- baseline is captured
- Builder cannot close without review evidence
- verification is recorded repo-locally
- fresh-agent handoff passes
- observability record captures bottlenecks
- cleanup loop can find stale harness state
- repeated failures become tests, scripts, docs, or skill rules

If any item is missing, the system is not L5 yet.

Current baseline verification: `references/l5-verification.md`.

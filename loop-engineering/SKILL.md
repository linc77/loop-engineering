---
name: loop-engineering
description: Use when the user says "use loop-engineering <objective>" or an engineering task should be handled by agent-first iteration, multi-agent feedback, or externally verified loops instead of one-shot coding.
argument-hint: "<objective>"
---

# Loop Engineering

Use this skill when the user wants Codex to stop solving a problem ad hoc and instead build a feedback loop with external evidence, not model agreement.

## Input

- `$objective`: The engineering goal, bug, feature, or harness improvement to put into a loop.

Canonical user invocation:

```text
Use loop-engineering <objective>.
```

This means: design the loop, choose the lightest loop mode that still gives external evidence, and continue until the oracle passes, a blocker repeats, or human judgment is required. The user does not need to mention `/goal`.

## Goal

Turn the objective into an evidence-driven engineering loop:

```text
Choose loop weight -> Design loop -> Baseline -> Act -> Probe -> Compare -> Record -> Adjust -> Repeat
```

This skill is the design layer for evidence-driven engineering. When the user explicitly asks to use `/goal`, asks for a long task, or invokes this skill for a feature/bug that cannot be safely completed in one normal turn, design the loop first, then start or continue goal-mode execution. For small deterministic tasks, keep the loop local and record only the evidence needed for confidence.

Child skills:

- `loop-goal-design`: create or update repo-local goal files and short `/goal` commands
- `loop-probe-oracle`: design real feedback, baselines, and pass/fail oracles
- `loop-multi-agent`: separate Builder, Probe Runner, Critic, Handoff, Observer, and GC roles
- `loop-review`: run the Critic loop before success is claimed
- `loop-handoff`: verify fresh-agent continuity from repo-local records
- `loop-observability`: record bottlenecks, failed probes, blockers, and harness upgrades
- `loop-gc`: clean stale harness state
- `loop-skill-testing`: pressure-test the skill family itself

## Definition

A real feedback loop has all of these:

- **Actuator**: what the agent can change
- **Environment**: where the change runs
- **Probe**: command, test, UI action, API call, log query, file check, or human review that observes the result
- **Oracle**: explicit pass/fail or scoring rule
- **Baseline**: the probe result before the fix, preferably failing
- **Adjustment rule**: how the next attempt changes when the oracle fails
- **Record**: repo-local evidence that the loop ran

If any item is missing, first build that harness piece. Do not proceed as if the loop exists.

## Loop Weight

Choose the lightest loop that preserves evidence:

- **local loop**: one-turn analysis, small deterministic fix, tiny UI adjustment, or already-scoped bug. Required: compact loop contract, baseline probe, target probe, final verification, and live evidence when UI is involved. Optional: issue/verification files when useful.
- **focused repo loop**: small-to-medium code change where future agents need a record, but no long-running goal. Required: loop contract plus `docs/loop/issues/<slug>.md` and/or `docs/loop/verification/<slug>.md` if the repo has those directories. Do not create `docs/loop/goals/<slug>.md` unless continuity matters.
- **/goal loop**: long-running work, multi-step feature, cross-module behavior, repeated failure, unclear baseline, multi-agent review, PR preparation, harness upgrade, L4/L5 autonomy, or explicit user request for `/goal`.

Rules:

- Evidence is mandatory at every weight.
- Artifact volume scales with risk, duration, and future-agent continuity.
- A small task should not create a full goal/issue/verification stack unless the repo already depends on that stack or the failure must be remembered.
- Loop-generated docs live under `docs/loop/`: `goals/`, `issues/`, `verification/`, and optional `designs/` or `plans/`.
- `AGENTS.md`, `README.md`, and `docs/README.md` are repo maps only; update them only when the map must point future agents to `docs/loop/`.

## Harness Levels

Use the current level to choose the next harness upgrade:

- **L1**: Codex edits code only.
- **L2**: docs, tests, and run commands exist.
- **L2.5**: agent map, verification records, and issue records write failures back to repo.
- **L3**: stable tests, CI, UI acceptance, and architecture rules exist.
- **L4**: agent can reproduce, fix, verify, and prepare a PR.
- **L5**: agent review loop, observability, periodic cleanup, and low human bottleneck.

For L5, design loops for intake, build, probe, critique, handoff, review, merge, observability, and cleanup. Optimize for human decisions only where judgment is truly required.

When designing or upgrading this skill system toward L5, read `references/l5-skill-family.md`.

## Multi-Agent Loops

Use multiple agents only when they create independent feedback or separate write and verify responsibilities. Do not add agents just to get agreement.

Valid roles:

- **Orchestrator**: writes the loop contract, assigns roles, owns stop conditions
- **Builder**: changes the actuator, never declares final success alone
- **Probe Runner**: runs tests, UI actions, logs, API calls, or data checks and records raw evidence
- **Critic**: checks whether the oracle follows from the probe output
- **Handoff Agent**: tests whether a fresh agent can continue from repo-local records

Rules:

- Use one agent when the probe is deterministic and the task is small.
- Keep write scopes separate.
- A second agent is not feedback unless it runs a probe or answers a named review question.
- If using multiple agents, the loop contract must include `Agents:` with role, write scope, feedback source, and expected output.

## Non-Feedback

These do not count as feedback by themselves:

- the agent thinks the change is correct
- another model agrees without running a probe
- a summary, plan, or checklist
- static reasoning about code that was not executed
- "should work" based on similar projects

Model critique may suggest probes, but it is not the oracle.

## Core Rule

Failure means the harness is missing information or capability. Encode the missing capability into the repository before retrying the same class of work.

## Goal Mode

Choose goal mode before acting:

- **local loop**: use for one-turn checks, small deterministic fixes, tiny UI adjustments, or read-only analysis.
- **focused repo loop**: use for bounded code changes that need repo-local evidence but not a long-running goal file.
- **/goal**: use when the user explicitly asks for `/goal`, daily goal-driven work, a long task, multi-loop feature work, bugfixes requiring reproduce/fix/verify/record, or L4/L5 autonomy work.

Default: `Use loop-engineering <objective>` means choose the smallest loop weight that can prove the oracle. Use `/goal` when the request is long-running, risky, cross-module, repeatedly failing, autonomy-oriented, or explicitly asks for `/goal`.

For `/goal`, keep the command short and point it at repo-local context:

```text
/goal <objective>. Follow <repo goal file>. Continue until the oracle passes, a blocker repeats, or human judgment is required.
```

Do not put long operating instructions in the `/goal` command. Put them in `docs/loop/goals/<slug>.md`, `docs/loop/issues/<slug>.md`, and loop verification records.

## Steps

### 1. Define The Loop

Clarify the objective, scope, actuator, environment, probe, oracle, baseline command, retry rule, and stop conditions. If the user has a broad idea, write it into a concrete goal before implementation.

Do not say you will write a loop contract later. Write it now. If a field is unknown, mark it unknown and make the first probe discover it.

Use `loop-goal-design` when creating or updating a repo-local goal file.
Use `loop-probe-oracle` when probe, oracle, or baseline is unclear.
Use `loop-multi-agent` when role separation is needed.

**Success criteria**:
- The objective is one sentence.
- The loop design names actuator, environment, probe, oracle, baseline, adjustment rule, and record location.
- The oracle can be decided from the probe output. If not, change the probe or oracle.
- Multi-agent loops name each agent's role, write scope, feedback source, and expected output.
- Stop conditions distinguish success, blocked state, and human judgment.
- Any human judgment oracle names the exact review question and artifact.

Use this compact loop contract:

```text
Objective:
Harness level:
Loop weight:
Goal mode:
Agents (if multi-agent):
Actuator:
Environment:
Probe:
Oracle:
Baseline:
Adjustment rule:
Record:
Stop:
```

For vague quality goals, do not write "taste", "judgment", or "looks good" as the oracle. Use a mechanical scorecard when possible. If the oracle claims a future agent can continue, the probe must be a fresh-agent handoff test or an explicit handoff scorecard. If human judgment is needed, write it as: `Review question: <exact question>; Artifact: <file, screen, PR, or record>`.

### 2. Inspect The Harness

Read existing project maps and verification surfaces before proposing changes:

- `AGENTS.md`
- `README.md`
- `docs/README.md`
- `docs/loop/goals/`
- `docs/loop/issues/`
- `docs/loop/verification/`
- package scripts, test scripts, CI, or project-specific verify commands

**Success criteria**:
- Current repo state is understood from files, not memory.
- Missing harness pieces are listed.
- Existing user changes are preserved.

### 3. Create Or Update Harness Artifacts

Create only the minimal missing artifacts needed for the selected loop weight:

- `AGENTS.md` as a short map, not an encyclopedia
- `docs/README.md` as the knowledge map
- `docs/loop/goals/<slug>.md` for long-running goals
- `scripts/verify.*` or a package-level verify command
- `docs/loop/issues/<slug>.md` for the active gap
- test, fixture, seeded data, eval case, log query, or live verification script when no real probe exists

Artifact budget:

- **local loop**: prefer tests, commands, screenshots, logs, or response evidence. Do not add docs unless the result must be durable.
- **focused repo loop**: add a focused issue or verification record, not a goal file, unless future-agent continuation is part of the oracle.
- **/goal loop**: create or update the goal file, issue file, and verification record as needed.
- If a repository already has legacy `docs/goals/`, `docs/issues/`, or `docs/verification/`, read them as historical context but write new loop artifacts under `docs/loop/`.

**Success criteria**:
- For focused repo loops and `/goal` loops, future agents can find the status, issue or goal, and verification command from repo files.
- The artifacts are concise and scoped to the active objective.
- The probe can fail for the target bug or missing behavior.

### 4. Reproduce Before Fixing

Create observable failure evidence before editing production code. Use a failing test when practical; otherwise use a command reproduction, live UI verification failure, screenshot, log, database/file assertion, API response, or issue record.

**Success criteria**:
- The probe has been run against the current state.
- The failure is reproducible or clearly observed with exact evidence.
- The failure points to a specific missing capability.
- If the probe passes before the fix, the oracle is wrong or the issue is already fixed; redesign the loop before coding.

### 5. Implement The Smallest Fix

Change only what is needed for the active loop. Do not bundle unrelated refactors, cleanup, or product expansion.

**Success criteria**:
- The change maps directly to the issue or goal.
- Existing behavior outside the objective is preserved.
- The fix is small enough to verify in one loop.

### 6. Verify

Run the target probe first, then the repo's baseline verification command, such as:

```bash
pnpm verify
```

If UI behavior is involved, perform live desktop or browser verification using the available Browser, Chrome, or Computer Use tools.

**Success criteria**:
- The same probe that failed now passes under the same oracle.
- Automated verification passes.
- UI changes have live evidence when applicable.
- No verification result is inferred without a fresh run.

After verification, use `loop-review` before claiming success when the task changed code, docs, scripts, tests, or goal evidence.

### 7. Record Evidence

Record the probe output or observation, not just the agent's conclusion.

- **local loop**: record in the response, or in `docs/loop/verification/` only when durable evidence is useful.
- **focused repo loop**: write `docs/loop/verification/<slug>.md` and update the related `docs/loop/issues/<slug>.md` when those directories exist.
- **/goal loop**: write a verification record under `docs/loop/verification/` and update the related `docs/loop/issues/` or `docs/loop/goals/` file.

If the user explicitly forbids file edits during a read-only pressure test, record the evidence in the response and name the repo-local file that would be written in a real loop. Chat-only records do not count for normal engineering work.

The verification record should include:

- date
- change verified
- commands run
- observed result
- baseline/failing result when available
- oracle used
- live verification result, when applicable
- safety notes, when writes or external side effects are relevant

**Success criteria**:
- Verification evidence is durable enough for the selected loop weight.
- For focused repo loops and `/goal` loops, issue or goal status reflects `open`, `fixed`, `blocked`, or `needs-human-judgment`.
- For `/goal` loops, the next agent can continue without relying on chat memory.

Use `loop-handoff` when continuity or future-agent autonomy is part of the oracle.
Use `loop-observability` to record failed probes, repeated blockers, human review points, and harness upgrades.

### 8. Continue Or Stop

Continue the loop if the oracle fails or success criteria remain incomplete. Stop only when the oracle passes, when the same blocker is confirmed, or when human judgment is required.

**Success criteria**:
- The next action is explicit.
- There is no vague "probably done" state.
- Each failed loop changes one of: code, test, fixture, command, data, environment, or oracle.
- If using `/goal`, update or complete the goal based on verified evidence.

Use `loop-gc` when stale docs, fixed-open issues, duplicate goals, dead tests, unused scripts, or outdated skill rules are found.
Use `loop-skill-testing` when changing this skill family itself.

## Rules

- Do not treat failure as a prompt problem first.
- Choose the smallest loop weight that can prove the oracle.
- Do not let `/goal` carry long instructions; put detailed goals in `docs/loop/goals/*.md` and point `/goal` at the file.
- Keep `AGENTS.md` short and map-like.
- Do not claim success without fresh verification evidence.
- UI-related behavior requires live verification.
- Human judgment is a valid oracle only when the exact review question and artifact are named.
- Preserve unrelated user changes.
- Keep loop artifacts concise.

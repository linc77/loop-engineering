# Loop Engineering Skills

Codex skills for evidence-driven engineering loops.

`loop-engineering` is the entrypoint. It routes work through the lightest loop that can prove the result with external evidence: local loop, focused repo loop, or `/goal` loop.

## Skills

- `loop-engineering`: main router and loop contract
- `loop-goal-design`: repo-local goal contracts
- `loop-probe-oracle`: baseline probes and pass/fail oracles
- `loop-review`: critic loop before success is claimed
- `loop-handoff`: fresh-agent continuity checks
- `loop-observability`: bottleneck and failure records
- `loop-gc`: cleanup for stale loop artifacts
- `loop-multi-agent`: role separation for larger loops
- `loop-skill-testing`: pressure tests for the skill family

## Install

Copy the skill directories into your Codex skills directory:

```bash
cp -R loop-* ~/.codex/skills/
```

Then invoke:

```text
Use loop-engineering <objective>.
```

Loop-generated repository artifacts should live under `docs/loop/`.

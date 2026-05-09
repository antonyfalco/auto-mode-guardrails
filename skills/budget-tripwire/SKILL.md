---
name: budget-tripwire
description: Hard-halt a chain when wall-clock time, dollar cost, or token usage exceeds a declared threshold. Preserve state.
---

## When to use

On any autonomous chain where uncapped runtime is a real cost. Long research lanes, multi-lane parallel agents, generative work that compounds tokens.

The tripwire is not a soft warning. It is a hard halt. If the chain crosses a threshold, it stops. The operator decides whether to raise the threshold and resume, or accept the partial result.

## Thresholds

Three knobs, all optional, none defaulted:

- `--max-hours <N>` — wall-clock time since chain start.
- `--max-usd <N>` — cumulative API spend reported by the runner.
- `--max-tokens <N>` — cumulative tokens (input + output) reported by the runner.

If multiple are set, the first to trip wins.

## Behavior

1. The skill is invoked by the chain runner at every skill-completion boundary (not on every tool call — too noisy and too granular).
2. It reads the runner's accumulated metrics.
3. If any threshold is exceeded, it writes `tripwire.md` to the working directory and exits with code 2 (NEEDS-FIX) so the chain runner halts cleanly.
4. State preservation is the runner's responsibility, not this skill's. The skill only declares the halt.

## What `tripwire.md` looks like

```
# Budget tripwire fired

Threshold: --max-hours 6
Actual: 6.3 hours since chain start at 2026-05-09T08:14:22Z

## State

Last completed skill: <skill name>
Next planned skill: <skill name>

## Resume

Either raise the threshold and re-run with `--max-hours <N>`, or accept the partial result and run housekeeping skills only.
```

## What it does not do

- Does not estimate future cost. Only reports actual.
- Does not prorate across skills. Total cumulative usage is what trips it.
- Does not refund. There is no refund.

## Failure-mode notes

- If the runner reports zero tokens or zero dollars (sometimes happens on the first skill), the tripwire is a no-op. It does not fail the chain on missing telemetry.
- If `--max-hours` is set but the runner doesn't report wall-clock, the skill computes from its own start-of-chain timestamp.

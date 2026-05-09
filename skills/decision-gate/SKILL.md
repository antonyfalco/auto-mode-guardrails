---
name: decision-gate
description: Halt an autonomous chain at a branching choice instead of guessing. Surface the options inline. Resume from the gate when the operator picks.
---

## When to use

When an autonomous chain reaches a point where two or more reasonable next actions exist and the choice is not deterministic from current state. Examples: "promote v0.7.1 to v0.8 or run a substrate fix first?", "use the locked schema or the brief's schema?", "treat the evaluator's NEEDS-FIX as a halt or proceed-with-override?".

The decision-gate skill is the autonomous-mode counterpart to interactive confirmation. Where interactive mode would ask the operator and wait, autonomous mode often guesses or steamrolls. This skill is the third option: halt cleanly, write a structured note, exit.

## Behavior

1. Identify the branching point. The skill is invoked by other skills (or by chain orchestration) when they detect ambiguity. The caller passes a structured payload describing the decision.
2. Write a `decision-gate.md` file to the chain's working directory containing:
   - One-line description of the decision.
   - Two to four numbered options, each with a one-line consequence.
   - The recommended-default option (if there is a defensible one) plus the reason.
   - The single shell command the operator runs to resume past the gate.
3. Exit with code 2 (NEEDS-FIX). The chain runner halts.
4. On resume, the chain reads `decision-gate.md`, parses the operator's selected option from a `--gate-resolve <option-number>` flag (or from a `RESOLVE: <option>` line appended to the file), and continues.

## What it does not do

- Does not pick a default silently. If the recommended-default exists, it is named, but the chain still halts.
- Does not store options across multiple decision-gates. Each gate is independent. Stack-of-decisions is out of scope for v0.1.
- Does not block on operator response. It exits and the chain runner is responsible for the resume hook.

## Output contract

The `decision-gate.md` shape:

```
# Decision gate: <one-line description>

## Options

1. <option label> — <one-line consequence>
2. <option label> — <one-line consequence>
3. <option label> — <one-line consequence>

## Recommended default

Option <N>. <one-sentence reason>.

## Resume

Run: `chain resume --gate-resolve <N>` (or append `RESOLVE: <N>` to this file and re-run the chain).
```

## Failure-mode notes

- If the caller's structured payload lacks options, the gate writes a FAIL-shaped file and exits 1 (BLOCK). Decision gates without options are programmer error, not operator error.
- If the operator resumes with an option number outside the declared range, the chain runner must re-halt at the same gate, not pick the closest valid option.

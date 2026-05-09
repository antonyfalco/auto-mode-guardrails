---
name: preflight
description: Validate declared invariants before launching an autonomous chain. Refuse to launch if invariants fail. Output a single-page PASS / FAIL / WARN card.
---

## When to use

Before any autonomous Claude Code chain run that takes longer than fifteen minutes or modifies files outside the current working directory. Especially before runs that consume external API budget (long research lanes, image generation, MCP-heavy work).

## Inputs

- A `.guardrails.yml` at the repo root (or path passed via `--config`).
- Optional `--strict` flag: WARN-level findings are upgraded to FAIL.

## What it checks

The config declares invariants in four families. The skill walks each declared invariant and produces a verdict per check.

1. **Filesystem invariants.** File count under a path, frontmatter keys present, filename regex, file-size sanity.
2. **MCP-auth invariants.** Named MCP servers respond to a no-op call. Surface the failing server by name; do not surface tokens.
3. **Tool-availability invariants.** Required CLIs on PATH (`gh`, `jq`, `rg`, etc.).
4. **Operator-declared invariants.** Free-form shell expressions the operator wrote. Run with timeout; non-zero exit is FAIL.

## Output shape

Exactly one of:

- `PASS` — all invariants met. Exit 0. Print a one-line summary plus the count of checks.
- `WARN` — some non-blocking invariants failed. Exit 3. Print the failing checks with one-line context. Chain may proceed in non-strict mode.
- `FAIL` — at least one blocking invariant failed. Exit 1. Print the failing checks plus a recommended-action line per check. Chain must not launch.

The shape matches the canonical verdict contract from `evaluator-kit` (`PASS=0 / BLOCK=1 / NEEDS-FIX=2 / WARN=3`). FAIL maps to BLOCK.

## What it does not do

- Does not stage fixtures itself. The operator's job. This skill only verifies.
- Does not retry. One pass, one verdict.
- Does not modify `.guardrails.yml` or any project file.

## Example invocation

```bash
guardrails preflight                # default config path
guardrails preflight --strict       # WARN -> FAIL
guardrails preflight --config path/to/custom.yml
```

## Failure-mode notes

- If `.guardrails.yml` is missing, exit FAIL with a one-line note pointing to the example file in this repo. Do not silently proceed.
- If an MCP-auth check times out, treat as FAIL not WARN. Auth flakiness mid-chain is exactly the bug this skill exists to prevent.
- If an operator-declared check produces ambiguous output (exit 0 with `FAIL` in stdout), treat exit code as authoritative.

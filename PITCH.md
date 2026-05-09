# auto-mode-guardrails — PITCH

## Problem

Auto mode in Claude Code is great for stepping away — until it isn't. Long autonomous chains die on three predictable failures:

1. Fixtures weren't actually staged before the run started.
2. Bash wrappers swallow exit codes through `tee` and the chain proceeds past a halt that should have stopped it.
3. The agent hits a real branching decision and either guesses or rolls past it.

Today these get caught by reading logs after the fact. A six-to-nine hour autonomous chain run nearly burned because of failure (1). Failure (2) is so reproducible there's a whole section in `~/.claude/CLAUDE.md` warning about it. Failure (3) is the reason most operators don't trust autonomous mode for anything important.

## What ships

- **`preflight`** skill — declarative invariants in a project-local `.guardrails.yml` (file count, frontmatter shape, naming pattern, MCP auth status). Run before any chain. Refuses to launch if violated. Outputs a single-page `PASS / FAIL / WARN` card.
- **`pipefail-lint`** — scans shell wrappers in the repo for `tee`, `|`, `script`, or `logger` without `set -o pipefail`. Hookable as pre-commit and pre-launch.
- **`decision-gate`** skill — when an autonomous chain hits a branching choice, it halts with a `NEEDS-FIX`-shaped note carrying the options inline. Operator unblocks with a one-liner; chain resumes from the gate. Does not steamroll. Does not crash.
- **`budget-tripwire`** skill — `--max-hours`, `--max-usd`, `--max-tokens`. Hard halt with state preserved.

## Distinctive angle

Most "safer agent" tooling is observability after the fact. This is **refuse-to-launch** plus **halt-don't-guess**. Lines up with the broader fail-gracefully doctrine: `BLOCK` only when the operator can't fix it from chat; everything else is `NEEDS-FIX` and stays advisory.

## Surface

Single repo. Install script writes a hook into Claude Code settings and adds `guardrails` to PATH. Skills are pure markdown `SKILL.md` files (no Node runtime, no Python). Configuration is one YAML file per project.

## First users beyond Tony

- Anyone running `claude --dangerously-skip-permissions` for long jobs.
- Anyone shipping Claude Agent SDK agents to production.
- The pipefail bug alone is universal — every team with bash wrappers around long-running jobs has hit it.

## Status

v0.1 scaffolding lands via PR #1 (this one). Next work: `install.sh`, the actual `decision-gate` runtime hook, and a regression test that simulates the three failure modes.

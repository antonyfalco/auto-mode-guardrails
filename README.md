# auto-mode-guardrails

Refuse-to-launch and halt-don't-guess primitives for autonomous Claude Code runs.

Long autonomous chains die on three predictable failures:

1. Fixtures weren't actually staged before the run.
2. Bash wrappers swallow exit codes through `tee` and the chain proceeds past a halt.
3. The agent hits a real branching decision and either guesses or rolls past it.

This repo ships skills, a hook, and a tiny lint that catch all three before they burn a six-hour run.

See [PITCH.md](PITCH.md) for the full pitch (added in the first feature PR). Each skill lives under `skills/` with its own `SKILL.md`.

## Status

Early. v0.1 scaffolding lands via PR #1.

## License

MIT

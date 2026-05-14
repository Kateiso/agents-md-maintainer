# Context

This skill is designed for an environment that separates agent instructions into two layers:

- Global layer: `~/.agents/skills/AGENTS.md`
- Project layer: repository root `AGENTS.md`

Legacy compatibility may still involve `CLAUDE.md`, but new maintenance should converge onto `AGENTS.md`.

## Practical conventions

- Read global rules first, then project rules.
- Treat project `AGENTS.md` as the single maintained source when both `AGENTS.md` and `CLAUDE.md` exist.
- Keep project files reproducible inside the repo; avoid private local paths that only make sense on one machine.
- Prefer Git history for process memory; use `AGENTS.md` for durable rules and file indexes.
- Keep long policy details in referenced docs instead of bloating the main instruction file.

## Typical tasks

- create a missing project `AGENTS.md`
- migrate a repo from `CLAUDE.md`
- refresh stale file indexes after a refactor
- remove duplicated instructions across global and project scopes
- tighten wording so future agents can follow it reliably

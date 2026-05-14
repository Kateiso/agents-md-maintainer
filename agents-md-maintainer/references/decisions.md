# Decisions

## Why this skill exists

Existing community skills can generate or tidy `AGENTS.md`, but this environment has specific layering rules:
- global versus project scope
- `AGENTS.md` as the maintained name
- legacy `CLAUDE.md` compatibility without dual maintenance

This skill packages those rules into a repeatable workflow.

## Design choices

1. Keep `SKILL.md` operational.
   The main file focuses on when to trigger, how to classify scope, and how to edit safely.

2. Put rationale in references.
   The reasoning and background live in `references/` so the main skill stays short and usable.

3. Favor convergence over duplication.
   The skill encourages migration from `CLAUDE.md` to `AGENTS.md` instead of maintaining both forever.

4. Favor concise docs over exhaustive docs.
   The target outcome is a document that another agent can actually follow in one pass.

## Non-goals

- It does not replace README, architecture docs, or product specs.
- It does not define coding standards for every repo by itself.
- It does not auto-commit changes unless the user separately asks for Git actions.

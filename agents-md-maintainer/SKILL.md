---
name: agents-md-maintainer
description: Maintain, create, migrate, and trim AGENTS.md or legacy CLAUDE.md instruction files for coding agents. Use this whenever the user mentions AGENTS.md, CLAUDE.md, agent rules, repo instructions, memory files, project guidance, instruction drift, or wants to standardize agent docs into a short, reliable source of truth.
compatibility:
  tools: Read, Write, Edit, Bash
---

# Agents.md Maintainer

Keep agent instruction files short, layered, and trustworthy.

This skill is for maintaining the human-to-agent contract:
- global rules that apply across projects
- project rules that describe only this repository
- migration from legacy `CLAUDE.md` to `AGENTS.md`
- cleanup when instructions drift away from the current repo structure
- non-Git project-control folders that need a lightweight navigation contract

## Core principles

Use these principles throughout the workflow:
- Prefer one source of truth per scope.
- Keep instruction docs short; move long explanations into referenced documents.
- Put cross-project policy in the global `AGENTS.md`.
- Put repository facts, paths, commands, and constraints in the project `AGENTS.md`.
- Do not duplicate the same rule across global and project files unless the distinction itself matters.
- Preserve compatibility when a repo still has only `CLAUDE.md`, but converge future maintenance onto `AGENTS.md`.
- Make the next agent's job easier: the document should explain what to read, what to trust, and what not to edit.

## Official quality bar for a good `AGENTS.md`

Treat this as the minimum standard. A good `AGENTS.md` should be:

- Specific, not vague.
  Prefer concrete rules like commands, paths, naming conventions, and decision rules over soft advice.
- Structured for fast scanning.
  Use short headings and bullets so an agent can find the right rule in one pass.
- Actionable.
  Each important rule should imply a clear action, such as what to read first, what file to edit, or what command to run.
- Scoped.
  Keep global policy global and repo facts local. Do not blur ownership across files.
- Compact.
  Keep the main file lean enough that another agent can trust and reload it quickly.
- Updated with the repo.
  Remove stale paths, commands, and assumptions when the project changes.
- Explicit about edge cases.
  Say what to do when both `AGENTS.md` and `CLAUDE.md` exist, when only legacy files exist, or when instructions conflict.
- Safe and reviewable.
  Avoid hidden machine-specific dependencies in project docs unless they are truly reproducible and intentionally documented.

If a draft misses several of these properties, rewrite it rather than patching around the edges.

## When this skill should trigger

Use this skill when the user asks to:
- create or update `AGENTS.md`
- migrate `CLAUDE.md` to `AGENTS.md`
- clean up agent rules, repo memory, or instruction drift
- standardize project instructions across repos or worktrees
- decide what belongs in global instructions versus repo instructions
- review whether an instruction doc is too long, stale, duplicated, or unsafe

If the task is mainly about writing application docs or README content rather than agent instructions, do not use this skill.

## Scope and source-of-truth workflow

### 1. Identify the scope

Classify the request before editing:
- Global scope: edit the real global file only.
- Project scope: edit the repository root `AGENTS.md`.
- Migration scope: read legacy `CLAUDE.md`, then converge into `AGENTS.md`.
- Audit scope: diagnose drift first, then propose or apply the smallest useful fix.
- Control-folder scope: for non-Git project-control or archive directories, maintain a three-layer index: root `AGENTS.md`, root `00_README_索引.md` or equivalent, and short child-directory `README.md` files.

### 2. Read files in the right order

Always read in this order:
1. Global `AGENTS.md`
2. Project `AGENTS.md`
3. Project `CLAUDE.md` only if needed for compatibility or migration

If both project files exist:
- treat `AGENTS.md` as the only maintained source of truth
- do not keep both files in sync as parallel documents

If only project `CLAUDE.md` exists:
- read it as input
- create or converge to project `AGENTS.md`
- avoid introducing new long-term maintenance into `CLAUDE.md`

## Editing workflow

### 3. Diagnose before changing

Look for:
- stale file paths
- commands that no longer run
- duplicated rules across scopes
- project facts leaking into global docs
- local-machine-only paths inside project docs that cannot be reproduced in the repo
- missing guidance about which file is authoritative
- instruction bloat that makes the document hard to follow

Summarize the issues in plain language before or alongside the edit if the task is ambiguous or risky.

### 3.5 Review against the official-style checklist

Before finalizing, check whether the file:
- tells the agent exactly which instruction file is authoritative
- includes frequently used commands worth avoiding repeated search for
- records code style, naming, or architecture constraints only when they are real project conventions
- breaks dense policy text into smaller steps or bullets
- defines what to do in common edge cases and conflict cases
- stays short enough that a future agent can load it without wading through essays

If the answer is "no" for several items, revise the structure instead of only editing wording.

### 4. Apply minimal, reversible edits

Prefer the smallest change that restores clarity:
- fix bad paths
- tighten wording
- merge duplicates
- add a missing source-of-truth note
- add a compact file index when the repo changed
- move long explanations into a referenced doc instead of expanding `AGENTS.md`

Do not turn `AGENTS.md` into a walkthrough, changelog, or design document unless the user explicitly wants that.

For non-Git control folders, keep the three-layer index aligned:
- Root `AGENTS.md`: agent-facing rules, read order, authoritative index file, and maintenance rules.
- Root `00_README_索引.md` or equivalent: human-facing top-level directory map.
- Child `README.md` files: short local entry points for each major project, contest, archive, or activity folder.

### 5. Preserve layered ownership

Use this split:

Global `AGENTS.md`:
- cross-project rules
- shared workflows
- tool preferences
- organization-wide safety constraints

Project `AGENTS.md`:
- repo structure
- build/test commands
- project-specific naming and architecture constraints
- deployment or data-handling notes unique to the repo

Non-Git control folder `AGENTS.md`:
- state clearly that the folder is not a Git repository when applicable
- point to the human-facing index file
- define where future material should be placed
- avoid process logs; use compact rules and indexes only

## Migration rules

When migrating from `CLAUDE.md` to `AGENTS.md`:
- preserve useful project facts
- drop stale compatibility clutter
- do not blindly copy everything over
- rewrite for concision when the original file is verbose
- note that `AGENTS.md` is the maintained file going forward

If both files must temporarily coexist, make `AGENTS.md` authoritative and keep any compatibility note short.

## Output expectations

After editing, report:
- what scope was updated
- which file is now authoritative
- the main changes in one short paragraph or a few bullets
- any follow-up risk or cleanup still worth doing

If the change touched code or Git workflow instructions, remind the user about any validation or review gate that still applies.

## Final acceptance rubric

Use this rubric when judging whether the resulting `AGENTS.md` is good enough:

- Pass only if the file is concrete enough that another agent could act without guessing.
- Pass only if the document structure makes the read order and source of truth obvious.
- Pass only if repeated or stale instructions have been removed or collapsed.
- Pass only if the file fits the repo's current structure and commands.
- Pass only if long background material is linked out rather than dumped into the main file.

If the result does not pass, keep iterating.

## Reference files

Read these bundled references only when needed:
- `references/context.md`: local conventions for this environment and repo hierarchy
- `references/decisions.md`: design decisions for this skill
- `references/official-guidance.md`: distilled OpenAI and Anthropic guidance behind the skill

## Example prompts

Example 1:
Input: "把这个仓库的 CLAUDE.md 收敛成 AGENTS.md，并保留关键命令。"
Output: Create or update project `AGENTS.md`, migrate only the useful rules, and state that `AGENTS.md` is the source of truth.

Example 2:
Input: "全局 AGENTS 里混进了项目路径，帮我清一下。"
Output: Edit the global file so it keeps only cross-project rules and move any repo-specific facts out.

Example 3:
Input: "这个仓库结构变了，AGENTS.md 过时了。"
Output: Refresh the file index, commands, and constraints with minimal edits and call out what changed.

Example 4:
Input: "把这个文件夹移到我们的体系，并更新 index，以后同类活动放一起。"
Output: If the current folder is a non-Git project-control directory, organize the material into the appropriate child folder, update root `00_README_索引.md`, add or update the child `README.md`, and ensure root `AGENTS.md` records the maintenance rule.

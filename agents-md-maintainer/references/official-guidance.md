# Official Guidance Notes

This file distills the official ideas that informed the skill. It is intentionally paraphrased and concise.

## Anthropic

Anthropic's Claude Code guidance emphasizes keeping memory files:
- close to the work
- short and editable
- practical rather than essay-like
- useful for future runs that need reliable local context

That maps well to:
- project `AGENTS.md` as a compact operational file
- minimal duplication
- periodic cleanup when repo structure changes

Anthropic's memory best practices also explicitly favor:
- specificity over generic wording
- bullet-point structure under descriptive headings
- including frequently used commands, style preferences, and important architecture patterns
- periodic review as the project evolves

Useful references:
- https://docs.anthropic.com/en/docs/claude-code/memory
- https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills

## OpenAI

OpenAI's agent guidance emphasizes instructions that are:
- explicit
- action-oriented
- stepwise
- robust to ambiguity and edge cases

That maps well to:
- clear source-of-truth rules
- ordered read paths
- explicit migration behavior for legacy files
- concise output expectations after edits

OpenAI's practical guidance for agent instructions also stresses:
- break dense source material into smaller steps
- define clear actions for each step
- capture edge cases and conditional branches
- reduce ambiguity so the agent does not need to improvise policy

Useful references:
- https://platform.openai.com/docs/guides/agents
- https://platform.openai.com/docs/guides/agents#instructions
- https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/

## Combined takeaway

For `AGENTS.md` maintenance, the strongest shared pattern is:
- keep the file small enough to trust
- make the workflow explicit
- separate durable policy from project facts
- avoid ambiguous ownership between multiple instruction files
- prefer specific, structured, action-oriented guidance over broad prose
- include edge-case handling instead of assuming the happy path

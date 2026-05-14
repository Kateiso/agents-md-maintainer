# agents-md-maintainer

Codex skill for maintaining, migrating, and trimming `AGENTS.md` and legacy `CLAUDE.md` instruction files.

## Install

Ask your agent to install this skill from:

```text
https://github.com/Kateiso/agents-md-maintainer/tree/main/agents-md-maintainer
```

For Codex with the built-in skill installer, the command is:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --url https://github.com/Kateiso/agents-md-maintainer/tree/main/agents-md-maintainer
```

Restart Codex after installing so the new skill is loaded.

## Contents

- `agents-md-maintainer/SKILL.md`: main skill workflow and trigger rules.
- `agents-md-maintainer/references/`: background notes and design decisions.
- `agents-md-maintainer/evals/`: lightweight evaluation prompts.

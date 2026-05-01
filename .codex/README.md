# Codex Game Studio Assets

This directory contains the migrated studio system.

- `skills/`: Codex skill instructions. Each `SKILL.md` uses Codex-compatible `name` and `description` frontmatter.
- `agents/`: Studio-role reference prompts. These are not automatic Codex subagent registrations; read them to adopt a role perspective.
- `rules/`: Path-scoped standards for gameplay, engine, UI, networking, AI, tests, prototypes, and design docs.
- `docs/`: Workflow references, catalogs, and templates.
- `hooks/`: Portable shell validation scripts migrated from Claude Code hooks.
- `claude-hooks-migrated.reference.json`: Original hook wiring preserved as reference. Codex does not automatically execute Claude hook events from this file.

For runtime behavior, start with the repository-level `AGENTS.md`.

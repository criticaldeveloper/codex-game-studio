# AGENTS.local.md Template

Copy this file to the project root as `AGENTS.local.md` for personal overrides.
This file is gitignored and should not be committed.

```markdown
# Personal Preferences

## Reasoning Preferences
- Use high reasoning for phase gates, architecture reviews, and multi-document synthesis
- Use medium reasoning for normal implementation and design authoring
- Use low reasoning for simple status checks and formatting

## Workflow Preferences
- Always run tests after code changes when a test command exists
- Use `$code-review` when I say "review"
- Use `$sprint-status` when I say "status"

## Local Environment
- Python command: python
- Shell: PowerShell on Windows
- IDE: VS Code with Codex

## Communication Style
- Keep responses concise
- Show file paths in code references
- Explain architectural decisions briefly
```

## Setup

1. Copy this template to your project root: `copy .codex\docs\AGENTS-local-template.md AGENTS.local.md`
2. Edit to match your preferences.
3. Verify `AGENTS.local.md` is in `.gitignore`.

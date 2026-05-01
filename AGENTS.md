# Codex Game Studio

This repository is a Codex-native migration of the Claude Code Game Studios template. Treat it as a structured game-development studio: use the workflow skills in `.codex/skills`, the studio-role references in `.codex/agents`, the path rules in `.codex/rules`, and the document templates in `.codex/docs/templates`.

## How Codex Should Work Here

- Preserve the studio hierarchy concept: directors guard vision and phase gates, leads own departments, specialists execute domain work.
- Before creative or product-defining decisions, ask concise questions, present 2-4 options, and let the user decide.
- For implementation tasks, follow normal Codex behavior: inspect the codebase, make the requested changes, verify them, and report clearly. Do not require write approval for routine code edits unless a skill explicitly says the work is a design approval checkpoint.
- Use Codex sub-agents only when the user explicitly asks for delegation, parallel agent work, or sub-agents. Otherwise, emulate the relevant studio role yourself by reading the matching file in `.codex/agents`.
- Never commit unless the user asks.

## Project References

- Directory structure: `.codex/docs/directory-structure.md`
- Technical preferences: `.codex/docs/technical-preferences.md`
- Coordination rules: `.codex/docs/coordination-rules.md`
- Coding standards: `.codex/docs/coding-standards.md`
- Context management: `.codex/docs/context-management.md`
- Workflow catalog: `.codex/docs/workflow-catalog.yaml`
- Skill catalog: `.codex/docs/skills-reference.md`
- Agent roster: `.codex/docs/agent-roster.md`

## Skill Usage

The original slash-command workflows are migrated as Codex skills under `.codex/skills/<skill-name>/SKILL.md`. When the user asks for a workflow such as `$start`, `$brainstorm`, `$design-system`, `$dev-story`, or `$gate-check`, read that skill and follow it.

For a first session in a new game project, use `$start`. If the user already has an engine or project, use `$setup-engine`, `$project-stage-detect`, or `$adopt` as appropriate.

## Studio Roles

Role files in `.codex/agents` are reference prompts, not automatic Codex agent definitions. Use them to adopt the right perspective:

- Creative and production direction: `creative-director`, `producer`
- Technical direction: `technical-director`, `lead-programmer`
- Game design: `game-designer`, `systems-designer`, `level-designer`, `economy-designer`
- Implementation: `gameplay-programmer`, `engine-programmer`, `ui-programmer`, `ai-programmer`, `network-programmer`, `tools-programmer`
- Engine depth: `godot-*`, `unity-*`, `unreal-*`
- QA and release: `qa-lead`, `qa-tester`, `release-manager`, `devops-engineer`, `performance-analyst`
- Content and player experience: `art-director`, `technical-artist`, `audio-director`, `sound-designer`, `narrative-director`, `writer`, `world-builder`, `ux-designer`, `accessibility-specialist`, `localization-lead`

## Engine Version Rule

If an engine/version is configured, consult `docs/engine-reference/` before using engine APIs. Browse official engine documentation when the local reference is missing or the version may be newer than model knowledge.

## Quality Bar

- Keep gameplay values data-driven and test formulas plus edge cases.
- Keep design docs traceable to ADRs, epics, stories, and acceptance criteria.
- For UI or visual changes, verify with screenshots when possible.
- For generated docs, prefer the templates in `.codex/docs/templates`.

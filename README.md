# Codex Game Studio

Turn a single Codex workspace into a structured game-development studio.

This is a Codex-native migration of the [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) concept: 49 studio roles, 72 workflow skills, 12 validation hook scripts, 11 path-scoped rule files, and a large template library for design, production, QA, and release work.

## What's Included

| Category     | Count | Location                 | Purpose                                                                                                  |
| ------------ | ----: | ------------------------ | -------------------------------------------------------------------------------------------------------- |
| Studio roles |    49 | `.codex/agents/`         | Director, lead, specialist, engine, QA, production, and content role prompts                             |
| Codex skills |    72 | `.codex/skills/`         | Workflow instructions such as `$start`, `$brainstorm`, `$design-system`, `$dev-story`, and `$gate-check` |
| Hook scripts |    12 | `.codex/hooks/`          | Portable validation scripts migrated from Claude hooks; run manually or wire into your own automation    |
| Rules        |    11 | `.codex/rules/`          | Path-scoped coding and content standards                                                                 |
| Templates    |   39+ | `.codex/docs/templates/` | GDDs, ADRs, sprint plans, UX specs, QA docs, release notes, and more                                     |

## Codex Entry Point

Codex reads [AGENTS.md](AGENTS.md) as the project instruction file. That file explains how to use the migrated studio roles and skills while respecting Codex behavior:

- Use `.codex/skills/<name>/SKILL.md` when the user asks for a named workflow.
- Use `.codex/agents/*.md` as role references, not automatic Claude-style subagent configs.
- Use Codex sub-agents only when the user explicitly asks for parallel/delegated agent work.
- Preserve the collaborative design loop for creative decisions, while allowing normal Codex implementation flow for code changes.

## Common Workflows

Ask Codex to use one of these skills:

- `$start` for guided project onboarding.
- `$setup-engine godot 4.6`, `$setup-engine unity`, or `$setup-engine unreal` to configure engine assumptions.
- `$brainstorm` to create a game concept.
- `$map-systems` and `$design-system` to build GDDs.
- `$architecture-decision` and `$create-architecture` to create technical docs.
- `$create-epics`, `$create-stories`, and `$dev-story` to move from design into implementation.
- `$qa-plan`, `$smoke-check`, `$regression-suite`, and `$story-done` for verification.
- `$gate-check` to decide whether a phase is ready to advance.

See `.codex/docs/skills-reference.md` for the full catalog.

## Studio Hierarchy

The role library keeps the original three-tier studio model:

- Directors: `creative-director`, `technical-director`, `producer`
- Department leads: `game-designer`, `lead-programmer`, `art-director`, `audio-director`, `narrative-director`, `qa-lead`, `release-manager`, `localization-lead`
- Specialists: gameplay, engine, AI, networking, tools, UI, systems, level, economy, technical art, sound, writing, UX, performance, DevOps, analytics, security, accessibility, live ops, and community roles

Engine-specific role sets are included for Godot 4, Unity, and Unreal Engine 5.

## Project Structure

```text
AGENTS.md
.codex/
  agents/
  skills/
  hooks/
  rules/
  docs/
design/
docs/
production/
src/
```

## Notes On The Migration

Claude-specific files and references were translated to Codex equivalents:

- `CLAUDE.md` became `AGENTS.md`.
- `.claude/` became `.codex/`.
- Claude slash-command workflows became Codex skill folders with `name` and `description` frontmatter.
- Claude subagent definitions became Codex studio-role reference files.
- Claude hook settings were retained as reference material, but Codex does not automatically execute Claude hook events from `.codex/claude-hooks-migrated.reference.json`.

The original project license is preserved in [LICENSE](LICENSE).

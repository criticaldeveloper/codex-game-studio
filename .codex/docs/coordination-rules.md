# Studio Coordination Rules

1. **Vertical delegation**: Directors coordinate leads; leads coordinate specialists. Do not skip a tier for complex design, architecture, production, or release decisions.
2. **Horizontal consultation**: Same-tier roles may consult each other, but they do not make binding decisions outside their domain.
3. **Conflict resolution**: Escalate creative conflicts to `creative-director`, technical conflicts to `technical-director`, and schedule/scope conflicts to `producer`.
4. **Change propagation**: When a design change affects multiple domains, `producer` coordinates the impact pass.
5. **No unilateral cross-domain changes**: A role should not change another domain's artifacts without making the dependency explicit.

## Codex Effort Guidance

Use the current Codex model unless the user explicitly asks for a different model. Adjust reasoning effort by task risk:

| Effort | When to use |
| --- | --- |
| Low | Read-only status checks, formatting, simple lookups, and narrow summaries |
| Medium | Default implementation, design authoring, and analysis of individual systems |
| High | Multi-document synthesis, high-stakes phase gate verdicts, and cross-system holistic review |

Do not encode model names in skill frontmatter. Codex skills use only `name` and `description`.

## Role References

Role files in `.codex/agents` are reference prompts. In normal use, read the matching role file and apply that viewpoint in the current Codex session.

If multiple role inputs are independent, collect the perspectives before synthesizing a verdict. Example: `$review-all-gdds` can evaluate consistency and design theory in the same coordinated review pass.

## Codex Sub-Agents

Use actual Codex sub-agents only when the user explicitly asks for sub-agents, delegation, parallel agent work, or a team workflow that clearly requires multiple agents. Each sub-agent should receive a narrow, self-contained task and a disjoint write scope when code changes are involved.

## Parallel Work Protocol

When the user has asked for parallel agent work:

1. Start independent sidecar tasks before waiting for results.
2. Keep blocking work local when your next step depends on it.
3. Collect all completed results before making a final cross-domain decision.
4. If any role or sub-agent is blocked, surface it immediately.
5. Always produce a partial report when some work completes and other work blocks.

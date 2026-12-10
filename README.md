# skill-craft

A compact meta-skill for creating, revising, and pruning AI agent skills, `AGENTS.md` / `CLAUDE.md` files, and agent workflows.

It synthesizes:
- **Document & Context Engineering** (progressive disclosure, context pointers, positive targets, pretrained anchor terms, and observable completion criteria)
- **Agent Collaboration & Verification** (plain-language alignment, domain-term expansion, root-cause standards, empirical evidence over prose claims, and rule-to-code migration)

## Install

Copy [`SKILL.md`](SKILL.md) into your global or project skills directory:

- **Global (all projects):** `~/.gemini/config/skills/skill-craft/SKILL.md`
- **Project-local:** `.agents/skills/skill-craft/SKILL.md`

## Workflow at a Glance

1. **Align** — Restate requirements in plain language at kickoff and milestones; teach domain terms when goals are vague; set root-cause standards and leave implementation open.
2. **Filter Before Writing Prose** — Keep only unwritten conventions, rationale, and gotchas; push enforceable constraints up into architecture, types, linters, and tests.
3. **Write Tight** — Inline shared steps, disclose branch-specific material behind front-loaded pointers, choose invocation mode deliberately, and end every step with an observable criterion.
4. **Verify & Prune** — Exercise the real artifact with matched evidence (recordings, screenshots, benchmarks, parallel prototypes) and A/B test disputed prose rules to remove no-ops.

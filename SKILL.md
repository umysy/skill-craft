---
name: skill-craft
description: Create, revise, or prune a skill, AGENTS.md/CLAUDE.md, or agent workflow.
---

## 1. Align
- Restate requirements in plain, jargon-free language at kickoff and each milestone to catch misunderstandings early.
- When a goal is vague, teach concrete domain terms first (e.g., *hitstop* for "game feel"), then rewrite the requirement with the chosen terms.
- Hold an ambitious, root-cause bar; replace band-aid or minimal-diff patches with structural fixes.
- Specify outcomes and constraints; leave implementation open unless sequence matters.

## 2. Filter Before Writing Prose
- Document only unwritten conventions, rationale, and gotchas; read live facts (`package.json`, `--help`, file tree) from the environment.
- Solve failures and migrate existing rules at the highest layer possible:
  1. Architecture
  2. Types, linters, automated tests
  3. Empirical run & evidence
  4. Concise prose rule
  5. Manual inspection

## 3. Write Tight
- Inline shared steps; push branch-only reference behind a pointer with one front-loaded trigger per branch and the target file.
- Set `disable-model-invocation: true` on manual-only skills; keep model-invoked descriptions to distinct trigger branches.
- Anchor repeated concepts to one pretrained term (e.g., *red*, *tight*) instead of restating rules; state target behavior positively, and pair any hard prohibition with the allowed next action.
- End each step with a checkable, exhaustive criterion across all affected paths; split across a real context boundary if later steps still cause rushing.

## 4. Verify & Prune
- Run the real artifact and match evidence to claim: recording for motion/timing, screenshot for static state, same-workload benchmark for perf, parallel recorded prototypes for design choices.
- Keep one source of truth; delete stale, duplicate, code-enforceable, and no-op lines. A/B test disputed prose rules under fixed model, prompt, and state, and drop any that do not change outcomes.
- Done when every kept line is non-derivable and unenforceable in code, and every step ends in an observable criterion.

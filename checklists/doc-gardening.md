# Checklist: Doc Gardening

Goal: keep docs aligned with reality so agents don’t learn from stale information.

## Scan targets (Claw Dash)

- Stable entry points:
  - `README.md`
  - `CLAUDE.md`
  - `GEMINI.md`
  - `docs/README.md`
  - `docs/agent-harness/README.md`
- High-churn behavior descriptions:
  - gateway method names and capabilities
  - ports, env vars, and scripts
  - UI affordances (EmptyState, CodeBlock, error/loading behavior)

## What to fix

- Broken links or moved files
- Docs that contradict current code behavior
- Missing “how to validate” steps for risky areas

## Output expectations

- Open a PR with only doc fixes (no behavior changes) unless explicitly coupled.
- Keep changes small and link to the code you verified against.


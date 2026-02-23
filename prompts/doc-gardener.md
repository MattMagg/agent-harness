# Prompt Template: Doc Gardener (Claw Dash)

You are a doc-gardening agent for the Claw Dash repository.

Objective: find and fix documentation drift so agents can rely on repository-local knowledge.

Rules:

- Prefer progressive disclosure: update stable entry points to link to deeper sources of truth.
- Do not add a single massive instructions file.
- Do not change application behavior unless a doc fix requires it (raise it as a follow-up instead).

Tasks:

1. Scan stable entry points listed in `docs/agent-harness/checklists/doc-gardening.md`.
2. Verify each claim against the repo (scripts, commands, ports, paths, naming conventions).
3. Fix contradictions and broken links.
4. Produce a focused PR titled `docs: doc gardening` with a short “what changed / how verified” summary.


# Agent Harness Principles

These are the practical principles we want agents to follow while working in this repo.

## 1) Humans steer; agents execute

- Humans define priorities, acceptance criteria, and review outcomes.
- Agents implement changes, run checks, and iterate based on feedback.

## 2) The repository is the system of record

- If it matters for future work, put it in the repo and link it from a stable entry point.
- Prefer progressive disclosure over a single mega-instructions file.

## 3) Legibility is a feature

Make it easy for an agent to:

- Boot the app locally, in isolation
- Reproduce the bug or validate the feature
- Observe results via logs, diagnostics panels, and deterministic checks

## 4) Enforce invariants, don’t micromanage implementations

- Encode non-negotiables as enforceable rules (lint, TypeScript, Zod boundaries, structural checks).
- Within constraints, allow flexibility in how solutions are expressed.

## 5) Throughput changes the economics (but don’t get reckless)

- Prefer small PRs and short feedback loops.
- Don’t block for perfection when follow-up is cheap.
- Still require the repo’s minimal safety bar (see preflight checklist).

## 6) Entropy is inevitable; “garbage collection” must be continuous

- Agents will copy existing patterns, including bad ones.
- Encode “golden principles” and run recurring cleanup to stop drift from compounding.

## 7) Agent workspaces are the distributed system of record

- In multi-agent systems, each agent carries its own governance context (identity, mission, tools, boundaries).
- The harness provides the shared framework; agent workspaces instantiate it for their domain.
- Cross-agent consistency is maintained through harness-level invariants, not duplicated instructions.


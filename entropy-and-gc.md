# Entropy and “Garbage Collection”

Agents copy patterns that exist in the repo. If a bad pattern exists, it will spread unless the harness pushes back.

## Golden principles (mechanical where possible)

- Prefer shared utilities over one-off helpers so invariants stay centralized.
- Don’t build on guessed/unknown shapes at boundaries; validate or type it.
- Keep cross-cutting logic explicit and centralized.
- Keep docs short, linked, and accurate to real behavior.

## OpenClaw-specific entropy sources

Config-driven systems have distinct entropy patterns:

- **Config drift**: openclaw.json and workspace docs diverge silently. An agent's TOOLS.md lists capabilities that its `tools.deny` actually blocks. A binding references a channel that was archived.
- **Cron state pollution**: jobs accumulate `consecutiveErrors`, approach timeouts, or stop running without notice. Payload prompts drift from the harness resilience pattern.
- **Workspace staleness**: agent identity/mission docs describe behavior that no longer matches the agent's actual workload, tool access, or channel bindings.
- **Tool policy divergence**: agents reference tools in their docs that aren't in their allow list, or have tools allowed that their docs don't mention.

## Continuous cleanup beats big rewrites

Treat cleanup as routine maintenance:

- small refactors
- consistent UI pattern application
- removing dead code and unused abstractions
- updating docs when behavior changes

## Suggested recurring maintenance tasks (not yet automated here)

- **Doc gardening**: scan for stale docs (commands, ports, env vars, method names) and open fix PRs.
- **Drift scan**: search for duplicated helpers and consolidate.
- **Boundary scan**: identify places consuming `unknown` payloads without checks and add validation or safer rendering.

See the doc-gardening checklist and prompt templates in this folder.

## OpenClaw maintenance tasks (codified)

These are implemented as cron jobs with prompt templates in `agent-harness/openclaw/prompts/`:

- **Config drift detector** (`config-drift-detector.md`): weekly cross-reference of openclaw.json, cron/jobs.json, and all workspace files. Reports mismatches.
- **Workspace health auditor** (`workspace-auditor.md`): biweekly scan of all agent workspaces against the workspace-health checklist. Reports completeness and staleness.
- **Cron reconciler** (`cron-reconciler.md`): integrated into the existing cron watchdog. Identifies chronically failing jobs, timeout-approaching jobs, and stale schedules.


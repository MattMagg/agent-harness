# Agent Harness — OpenClaw Operations Layer

This layer extends the universal harness (`agent-harness/`) with governance specific to the OpenClaw platform — a config-driven multi-agent orchestration system with 5 agents, Slack command center, cron automation, and a local WebSocket gateway.

> **Prerequisite:** Read `agent-harness/principles.md` and `agent-harness/autonomy-levels.md` first — this layer assumes familiarity with the universal framework.

## Start here

1. `invariants.md` — OpenClaw-specific rules that must always hold true
2. `validation-loops.md` — Ordered fastest-to-slowest checks after any change
3. `checklists/config-change-preflight.md` — Run before editing openclaw.json or cron/jobs.json
4. `checklists/workspace-health.md` — Audit each agent workspace for completeness
5. `prompts/` — Maintenance prompt templates for automated cron jobs

## Architecture context

OpenClaw is configuration-driven. The key artifacts are:

- **`openclaw.json`** — Master config: agents, channels, plugins, gateway, auth
- **`cron/jobs.json`** — Scheduled automation: cron expressions, agent payloads, delivery
- **Agent workspaces** — Per-agent governance docs (IDENTITY, SOUL, USER, AGENTS, HEARTBEAT, TOOLS)
- **Slack channels** — Command center with bound agent channels and system channels
- **Gateway** — Local WebSocket on port 18789 with token auth

Five agents: Forge (main), Forge-OPS (openclaw-ops), Matt (messaging), HI Ops (hidden-industries), Mktopia (marketopia).

## Files in this layer

- `invariants.md` — 6 invariant rules with verification methods
- `validation-loops.md` — 6 validation loops ordered fastest → slowest
- `checklists/config-change-preflight.md` — Pre-edit checklist for config files
- `checklists/workspace-health.md` — Per-agent workspace audit checklist
- `prompts/config-drift-detector.md` — Weekly config cross-reference prompt
- `prompts/workspace-auditor.md` — Biweekly workspace health audit prompt
- `prompts/cron-reconciler.md` — Cron job health classification prompt

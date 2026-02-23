# Repository Knowledge (System of Record)

Goal: make the repo self-explanatory to an agent starting from scratch, without stuffing everything into one file.

## Progressive disclosure structure (recommended)

Stable entry points (keep these short and link outward):

- `README.md` (human + high-level)
- `CLAUDE.md` / `GEMINI.md` (agent bootstrap)
- `docs/README.md` (docs map)
- `docs/agent-harness/README.md` (agent harness map)

Deeper sources of truth (point to these; don’t duplicate them):

- Feature specs and task trackers: `specs/`
- Plans/audits: `docs/plans/`
- Durable learnings: `docs/session-memory/`

## Progressive disclosure structure (OpenClaw)

Stable entry points (keep short and link outward):

- `openclaw.json` (system source of truth — agents, channels, plugins, gateway)
- `agent-harness/README.md` (governance framework entry point)
- `agent-harness/openclaw/README.md` (OpenClaw-specific governance)
- Each agent’s `AGENTS.md` (agent-specific mission and compliance)

Deeper sources of truth (point to these; don’t duplicate):

- Agent workspace docs: `workspace*/IDENTITY.md`, `SOUL.md`, `USER.md`, `HEARTBEAT.md`, `TOOLS.md`
- Cron configuration: `cron/jobs.json`
- Design/audit docs: `docs/plans/`
- Harness checklists and prompts: `agent-harness/openclaw/checklists/`, `agent-harness/openclaw/prompts/`

## What to write down (and where)

- **Decisions that affect future work** → add a short doc and link it from `docs/README.md` (or an appropriate spec).
- **Non-obvious constraints/invariants** → `docs/agent-harness/invariants-and-guardrails.md`
- **How to validate** (commands, manual steps) → checklist in `docs/agent-harness/checklists/`
- **”We learned this the hard way”** → `docs/session-memory/` with date prefix
- **Agent mission or behavior changes** → update the agent's `AGENTS.md` and verify harness compliance section
- **Config changes** → update affected workspace docs in the same commit
- **New cron jobs** → ensure payload follows resilience pattern from `agent-harness/openclaw/invariants.md`

## When to update docs

Update documentation when:

- a command changes (`package.json` scripts, ports, env vars)
- a “known limitation” changes (gateway methods, protocol, constraints)
- a behavior changes in a user-facing way (UI, polling, reconnection logic)
- an invariant is added/removed (linting rules, boundary validation, architectural constraints)

## Avoid these failure modes

- One giant instructions file that no one maintains.
- Duplicating the same information across multiple docs (prefer links).
- Docs that describe an idealized system instead of the real current behavior.
- Agent workspace docs that describe tools the agent can't actually use (check `tools.allow`/`deny`).
- Cron job prompts that lack resilience rules.
- Config changes without corresponding doc updates.


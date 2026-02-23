# Autonomy Levels for Agents

This system is operated agent-first, but not all changes are equally safe. Use these levels to decide how strict validation must be.

## Unified L0-L3 Framework

| Level | Risk | Color | What's Allowed | Validation Required | Escalation |
|-------|------|-------|----------------|---------------------|------------|
| **L0 — Observe** | None | --- | Reads, searches, status checks, analysis | None | Never |
| **L1 — Annotate** | Low | 🟢 | Doc updates, workspace edits, labels, reactions, log output | Self-check (links valid, no stale refs) | Only if changing stable entry points |
| **L2 — Execute** | Medium | 🟡 | Sends, writes, config reads, task updates, drafts, cron reporting | Domain validation loop | If affecting shared state or external recipients |
| **L3 — Alter** | High | 🔴 | Config changes, agent policy, gateway ops, deploys, deletes, bulk ops | Full validation + diff review + rollback plan | Always — human approval required |

> **Color shorthand:** 🟢 = L1, 🟡 = L2, 🔴 = L3. These are used for backward compatibility with per-agent approval tiers. Always prefer the L0-L3 naming for clarity.

## Domain Examples

### Claw Dash (code repository)

| Level | Examples |
|-------|----------|
| L0 | Read source files, check git status |
| L1 | Update docs under `docs/`, modify `src/components/**` (UI-only) |
| L2 | Modify `src/server/**` (tRPC surface), run `npm run lint && npm run build` |
| L3 | Modify `src/lib/gateway/**`, change merge gates or architectural boundaries |

### OpenClaw (config-driven operations)

| Level | Examples |
|-------|----------|
| L0 | `openclaw status`, read config, check cron state, search memory |
| L1 | Update workspace docs, edit HEARTBEAT.md, add Slack reactions/labels |
| L2 | Send messages, create drafts, update ClickUp tasks, report cron results |
| L3 | Edit openclaw.json, modify agent tool policies, change cron schedules, gateway operations |

## Escalate to a human when judgment is required

Examples that apply across all domains:

- A tradeoff that affects long-term maintainability (new subsystem, new invariant)
- Changing merge gates, validation policy, or architectural boundaries
- Changes that alter operator trust (diagnostics, reconnection semantics, safety controls)

OpenClaw-specific escalation triggers:

- Any config change that affects agent behavior or tool access
- Gateway mode changes (local ↔ remote, TLS settings)
- Channel policy changes (adding/removing channels, changing allowFrom)
- Cron schedule changes that affect business-critical workflows
- Any destructive operation (deleting sessions, removing agents, purging history)

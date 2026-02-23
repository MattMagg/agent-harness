# Validation Loops (OpenClaw Operations)

Ordered fastest → slowest. Use the fastest loop that covers your change.

## 1. Config validation (seconds)

**Command:** `openclaw doctor --non-interactive`
**Checks:** Malformed config, missing env vars, broken references, plugin integrity
**When:** After ANY edit to openclaw.json or .env

## 2. System health (seconds)

**Command:** `openclaw status --deep`
**Checks:** Gateway connectivity, agent health, channel status, session counts
**When:** After config changes that affect agents, channels, or gateway

## 3. Health metrics (seconds)

**Command:** `openclaw health --json`
**Checks:** Machine-readable health metrics for dashboards and automated monitoring
**When:** For programmatic health assessment or dashboard refresh

## 4. Channel connectivity (seconds-minutes)

**Command:** `openclaw channels status --probe`
**Checks:** Live connectivity to all configured channels (Slack, BlueBubbles)
**When:** After channel config changes or when channel health is suspect

## 5. Cron state (manual read, seconds)

**Method:** Read `cron/jobs.json`, inspect each job's `state` block
**Checks:** `lastStatus`, `consecutiveErrors`, `lastDurationMs` vs `timeoutSeconds`, staleness
**When:** After cron config changes, or as part of regular monitoring

## 6. Workspace cross-reference (manual, minutes)

**Method:** Compare each agent's workspace docs against openclaw.json
**Checks:** IDENTITY matches config, TOOLS.md matches tool policies, bound channels match bindings, HEARTBEAT aligns with cron workload
**When:** After agent config changes, or as part of biweekly health audit

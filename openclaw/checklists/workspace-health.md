# Checklist: Workspace Health Audit (OpenClaw)

Run this against each agent workspace to verify completeness and consistency.

## Per-agent checks

For each agent in `agents.list[]`, verify:

### File completeness
- [ ] IDENTITY.md exists and is not a template (contains actual name, creature, vibe, emoji)
- [ ] SOUL.md exists and is not a template (contains actual principles and tone)
- [ ] USER.md exists and is not a template (contains Matt's profile for this agent's context)
- [ ] AGENTS.md exists and is not a template (contains actual mission, operating mode, domain areas)
- [ ] HEARTBEAT.md exists (may be empty if agent has no periodic checks)
- [ ] TOOLS.md exists and is not a template (contains actual tool inventory)

### Config-docs alignment
- [ ] IDENTITY.md `name` and `emoji` match `agents.list[].identity.name` and `identity.emoji` in openclaw.json
- [ ] AGENTS.md "Bound channel" matches the agent's entries in `bindings[]` in openclaw.json
- [ ] AGENTS.md harness compliance section maps actions to L0-L3 levels (not just color emojis without level references)
- [ ] TOOLS.md lists only tools the agent can use per `tools.allow`/`tools.deny` in openclaw.json
- [ ] TOOLS.md does not omit tools that are allowed in config (documentation gap)
- [ ] HEARTBEAT.md tasks align with the agent's current cron job workload in `cron/jobs.json`

### Currency
- [ ] No references to archived Slack channels (check against known archived list)
- [ ] No references to tools or capabilities that have been removed
- [ ] No stale relationship/contact information (Matt agent)
- [ ] No outdated CLI commands or file paths

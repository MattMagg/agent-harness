# Checklist: Config Change Preflight (OpenClaw)

Run this before editing openclaw.json or cron/jobs.json.

- [ ] Identify the change's autonomy level (see `agent-harness/autonomy-levels.md`)
  - L1-L2: proceed with validation
  - L3: get human approval before executing
- [ ] Read the current config state — understand what you're changing and why
- [ ] If a .bak file exists from a recent edit, verify the previous change is stable before making another
- [ ] Confirm the validation commands you will run after:
  - Minimum: `openclaw doctor --non-interactive`
  - If agent/channel/gateway: also `openclaw status --deep`
  - If channels: also `openclaw channels status --probe`
- [ ] Confirm rollback path:
  - Which .bak file to restore from?
  - Which specific keys to revert?
- [ ] If touching agent config (`agents.list[]`):
  - Will the agent's workspace docs still be accurate after this change?
  - Does TOOLS.md still match the new tool policies?
  - Does AGENTS.md Slack section still match the new bindings?
- [ ] If touching cron jobs:
  - Does the payload include RESILIENCE RULES?
  - Is `bestEffort: true` set on delivery for non-critical announcements?
  - Is `timeoutSeconds` reasonable (not exceeding 600s without justification)?
- [ ] Run `openclaw doctor --non-interactive` after the change
- [ ] If doctor passes, verify the specific thing you changed is working as expected

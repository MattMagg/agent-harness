# Invariants (OpenClaw Operations)

These rules must always hold true in the OpenClaw system. Each invariant includes how to verify it.

## 1. Config shape rules

**Rule:** Every agent in `agents.list[]` must have `id`, `identity`, `tools`, `groupChat` fields. Every `agentId` in `bindings[]` must reference an agent in `agents.list[]`. Every `agentId` in `cron/jobs.json` must reference an agent in `agents.list[]`.

**Verify:** `openclaw doctor --non-interactive` catches most of this. For bindings/cron cross-reference, read the files and compare.

## 2. Workspace completeness

**Rule:** Every agent in `agents.list[]` must have a workspace directory containing non-template versions of: IDENTITY.md, SOUL.md, USER.md, AGENTS.md, HEARTBEAT.md, TOOLS.md.

**Verify:** Use the workspace-health checklist (`checklists/workspace-health.md`). A template file is one that still contains placeholder instructions like "pick a name" or "[fill in]".

## 3. Tool policy alignment

**Rule:** An agent's TOOLS.md must only describe tools the agent can actually use per its `tools.allow`/`tools.deny` in openclaw.json. Conversely, if a tool is allowed in config but not mentioned in TOOLS.md, that's a documentation gap.

**Verify:** Read the agent's entry in openclaw.json and compare with TOOLS.md. Flag mismatches.

## 4. Cron resilience pattern

**Rule:** Every cron job payload must include RESILIENCE RULES in the message text. Jobs with non-critical delivery should have `bestEffort: true`. Every job must have `timeoutSeconds` set to a reasonable value (not exceeding 600s without justification).

**Verify:** Read `cron/jobs.json` and check each enabled job's payload and delivery block.

## 5. Secrets hygiene

**Rule:** `openclaw.json` must not contain raw API keys, tokens, or passwords — only `${VAR_NAME}` references that resolve from `.env`. Auth tokens belong in dedicated credential files, never in workspace docs or config.

**Verify:** Search openclaw.json for patterns that look like raw tokens (long alphanumeric strings, strings starting with `sk-`, `xoxb-`, `xapp-`, etc.).

## 6. Channel binding consistency

**Rule:** Every entry in `bindings[]` must reference a channel ID that exists in `channels.slack.channels`. Every agent's AGENTS.md "Bound channel" section must list the same channel(s) as its bindings in openclaw.json.

**Verify:** Cross-reference `bindings[]` channel IDs with `channels.slack.channels` keys. Then cross-reference with each agent's AGENTS.md Slack section.

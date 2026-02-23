# Checklist: Change Preflight (Agents)

Run this before starting any non-trivial change.

- [ ] Identify the change’s autonomy level: `docs/agent-harness/autonomy-levels.md`
- [ ] Locate the source of truth (spec/plan/docs) and link it in the PR description
- [ ] Confirm the validation loop you will run (lint/build/probe/manual smoke)
- [ ] Confirm you’re not about to add a one-off helper that duplicates an existing utility
- [ ] If you’re touching boundaries (gateway, tRPC, config), define/validate shapes (Zod or typed protocol defs)
- [ ] If you’re updating behavior, update docs that describe that behavior (don’t leave drift)


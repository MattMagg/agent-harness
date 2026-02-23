# Legibility and Feedback Loops

When agents can’t *observe* the system, they guess. This repo should bias toward observable, reproducible, local validation loops.

## Make the system bootable (and isolatable)

- Local dev starts with `npm run dev` (custom `server.ts`).
- Gateway connectivity is the hard dependency; validate early with `npm run probe`.

## Make the system observable (OpenClaw)

- System health starts with `openclaw doctor --non-interactive` — catches malformed config and broken references.
- Deep diagnostics via `openclaw status --deep` — gateway, agents, channels, sessions.
- Machine-readable metrics via `openclaw health --json` — for dashboards and automated monitoring.
- Channel connectivity validated via `openclaw channels status --probe`.

## Boundary legibility: validate shapes at the edges

In this repo, the key “edges” are:

- Gateway protocol frames and payloads (`src/lib/gateway/`)
- tRPC procedure inputs (Zod schemas in `src/server/routers/`)
- UI data consumption (components should handle `unknown` defensively where gateway schemas evolve)

## Boundary legibility (OpenClaw)

In the OpenClaw system, the key "edges" are:

- Config file shapes: `openclaw.json` agent entries, `cron/jobs.json` job payloads
- Agent workspace docs: the contract between the harness and each agent's behavior
- Cron job prompts: the instructions that define what automated agents actually do
- Tool policies: the `allow`/`deny` lists that constrain what agents can access

## Feedback loops to prefer (fastest → slowest)

1. **Static checks**: `npm run lint`, `npm run build` (fast signals on regressions)
2. **Protocol checks**: `npm run probe` after gateway/protocol changes
3. **Manual smoke checks**: open dashboard and validate the flow you touched (especially system diagnostics and any session/cron screens)

**OpenClaw feedback loops (fastest → slowest):**

1. **Config validation**: `openclaw doctor --non-interactive`
2. **System health**: `openclaw status --deep`
3. **Health metrics**: `openclaw health --json`
4. **Channel probe**: `openclaw channels status --probe`
5. **Cron state**: read `cron/jobs.json` state blocks
6. **Workspace cross-reference**: verify docs match config

## Evidence over intuition

When fixing a bug, prefer capturing evidence in the PR:

- How to reproduce (commands + clicks)
- The observable failure mode (UI state, logs, diagnostics)
- The validation step proving it’s fixed

If you can’t reproduce, treat that as a missing harness capability and improve the harness (docs/tooling) rather than guessing at a fix.


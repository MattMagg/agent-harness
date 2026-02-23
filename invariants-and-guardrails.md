# Invariants and Guardrails

These invariants are meant to be enforceable rules that prevent drift, without prescribing every implementation detail.

## Protocol and boundary invariants (Claw Dash)

- **Gateway methods use dot notation** (e.g. `sessions.list`, not `sessions:list`).
- **Handshake is a framed request**: the first message is a request frame with `method: "connect"` that wraps connect params (see `scripts/gateway-probe.ts` for the canonical example).
- **Validate inputs at boundaries**: tRPC procedures should define Zod input schemas; don’t accept “whatever shape” and hope it works.
- **Don’t “YOLO” unknown data shapes**: if the gateway payload is uncertain, either (a) type it and validate, or (b) explicitly handle it as unknown with robust display/fallback UX.

## Architectural invariants (Claw Dash)

These match the existing module structure and should remain true as the codebase grows:

- `src/lib/` is reusable core logic; it should not import UI components.
- `src/server/` is the server-side boundary and should stay thin (tRPC procedures that delegate to `src/lib/`).
- `src/components/` is UI; keep protocol logic out of components where possible.

If you introduce a new cross-cutting subsystem (auth, telemetry, caching), make it explicit and centralized rather than scattered.

## “Taste invariants” (UI consistency)

The repo already encodes some UI taste as conventions (see `GEMINI.md`):

- Prefer `EmptyState` for empty results, not raw text.
- Prefer `CodeBlock` for JSON/raw payload viewing.

When you establish a new UI pattern (loading skeleton, error panel, layout), treat it as an invariant: use it everywhere and document it once.

## Cross-domain invariants

These apply to any system managed by the harness, regardless of domain:

- **Workspace completeness**: every agent in the system must have non-template identity, mission, and tool documentation. Incomplete workspaces produce agents that guess instead of following explicit governance.
- **Config-docs alignment**: documented behavior (in workspace docs, checklists, READMEs) must match actual system configuration. When config changes, docs update in the same commit or immediately after.
- **Secrets hygiene**: no raw secrets in configuration files or workspace docs. Use environment variable references (`${VAR_NAME}`) or secure storage. Auth tokens belong in dedicated credential files, not in agent instructions.
- **Boundary validation at edges**: whether the edge is a tRPC procedure (Claw Dash) or a config file read (OpenClaw), validate shapes at boundaries. Don't guess at data shapes.

See domain-specific invariants in:
- Claw Dash: sections above
- OpenClaw: `agent-harness/openclaw/invariants.md`

## How to enforce (now vs. next)

**Now (already present):**

- TypeScript strictness (see `tsconfig.json`)
- ESLint Next.js presets (see `eslint.config.mjs`)
- Zod boundary validation in tRPC routers (repo convention)
- Agent workspace file structure (IDENTITY, SOUL, USER, AGENTS, HEARTBEAT, TOOLS)
- OpenClaw config validation via `openclaw doctor`

**Next (optional harness upgrades, not yet implemented):**

- Structural checks to enforce import boundaries (e.g., forbid `src/lib/**` importing `src/components/**`)
- Doc structure/link checks (ensure stable entry points always link to the newest sources of truth)
- Small, recurring “harness maintenance” tasks that open focused PRs (doc gardening, drift cleanup)
- Recurring workspace health audits (see `agent-harness/openclaw/prompts/workspace-auditor.md`)
- Config drift detection (see `agent-harness/openclaw/prompts/config-drift-detector.md`)


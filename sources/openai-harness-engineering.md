# Notes: “Harness engineering: leveraging Codex in an agent-first world” (OpenAI)

**Article**: https://openai.com/index/harness-engineering/  
**Published**: February 11, 2026  
**Author**: Ryan Lopopolo

This file is a repo-local summary of the article’s concrete guidance, organized to match its table of contents.

## What “harness engineering” means (in the article)

The article frames *harness engineering* as shifting engineering effort “up” the stack: from writing most of the code directly to designing the environment, feedback loops, guardrails, and repository knowledge that allow coding agents to do reliable work at scale.

## Section-by-section takeaways

### We started with an empty git repository

- The team used a forcing function: **no manually written code**; humans steer and validate, agents execute.
- The focus becomes maximizing the scarce resource: **human time and attention**.

### Redefining the role of the engineer

- Early progress is slow when the environment is underspecified; the agent lacks tools/structure to advance high-level goals.
- When tasks fail, the fix is usually not “try harder”; it’s identifying missing capability and making it **legible and enforceable** for the agent.
- Work “depth-first”: create smaller building blocks (design → code → review → tests) that unlock bigger tasks.

### Increasing application legibility

- As throughput increases, human QA becomes the bottleneck; increase capability by making UI/logs/metrics directly legible to the agent.
- Make the app runnable per **git worktree** so agents can spin up isolated instances for changes.
- Integrate UI-driving/inspection capabilities (e.g., via Chrome DevTools Protocol) so the agent can reproduce bugs and validate fixes against real UI behavior.

### We made repository knowledge the system of record

- Context management becomes central: the lesson is “**give the agent a map**,” not a huge instruction dump.
- The “one big `AGENTS.md`” approach fails; instead: **progressive disclosure** with a small stable entry point and pointers to deeper sources of truth.
- Mechanical enforcement: linters/CI can validate structure/cross-links; a recurring “doc gardening” agent can scan for stale docs and open fix PRs.

### Agent legibility is the goal

- The codebase is optimized for the **agent’s legibility**.
- Knowledge outside the repo (docs in other tools, chat threads, or people’s heads) is not accessible; repo-local versioned artifacts are what the agent can see.

### Enforcing architecture and taste

- Documentation alone does not keep a fully agent-generated codebase coherent.
- Enforce **invariants** (not micromanaged implementations) so agents can ship fast without undermining foundations.
- Example invariant: require parsing/validating data shapes at boundaries (implementation flexible; agent often chooses tools like Zod).
- Use custom linters/structural tests and a small set of “taste invariants”; write lint error messages to include remediation instructions that become useful agent context.

### Throughput changes the merge philosophy

- With agent throughput exceeding human attention, traditional blocking norms can become counterproductive.
- The described approach: minimal blocking merge gates, short-lived PRs, follow-up runs for flakes; “corrections are cheap, waiting is expensive” (a tradeoff that depends on context).

### What “agent-generated” actually means

- “Agent-generated” includes *everything in the repo*: product code/tests, CI/release tooling, internal dev tools, documentation/design history, evaluation harnesses, and even scripts that manage the repo.

### Increasing levels of autonomy

- As more of the loop is encoded (testing, validation, review, recovery), agents can end-to-end drive work from a single prompt.
- The article lists an end-to-end loop including: validating state, reproducing bugs, recording evidence, implementing, validating by driving the app, opening PRs, addressing feedback, remediating build failures, escalating only when judgment is required, and merging.

### Entropy and garbage collection

- Full autonomy introduces drift: agents replicate patterns already in the repo (including uneven/suboptimal ones).
- Manual cleanup (“AI slop Fridays”) does not scale; instead: encode “golden principles” as mechanical rules and run recurring cleanup tasks.
- The article analogizes this to garbage collection: pay down debt continuously in small increments so it doesn’t compound.

### What we’re still learning

- Long-horizon architectural coherence remains uncertain; the “discipline” increasingly lives in scaffolding (tooling, abstractions, feedback loops) rather than individual code changes.

## Terms and phrases used as definitions

- **Humans steer, agents execute**: humans prioritize, specify intent/acceptance, and validate outcomes; agents do the implementation and iteration.
- **Legibility (for agents)**: making code + the operational surface (UI, logs, metrics) inspectable/usable in-context so agents can reason and validate.
- **Progressive disclosure**: small stable entry point that points to deeper, more specific sources of truth.
- **Invariants / taste invariants**: enforceable rules that preserve architecture and consistency without prescribing full implementations.
- **Doc gardening**: recurring process/agent that keeps documentation aligned with real code behavior.
- **Entropy / garbage collection**: drift and “AI slop” are treated as an expected byproduct that must be countered continuously with recurring cleanup + enforced rules.


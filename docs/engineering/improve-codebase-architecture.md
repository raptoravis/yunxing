## What it does

`improve-codebase-architecture` finds structural problems that make a concrete change hard, compares alternatives, and presents a scoped recommendation with current and proposed diagrams. When implementation is authorized, it carries the selected refactor through verification while preserving supported behavior.

It uses relevant code, tests, decisions, and Git history as evidence. The goal is clearer ownership and easier changes, rather than a particular directory layout or a larger collection of abstractions.

## When to reach for it

Use it when routine work requires synchronized edits across modules, ownership is unclear, or important behavior is difficult to test:

- `/improve-codebase-architecture review the import pipeline without editing`
- `/improve-codebase-architecture explain why changing validation touches so many files`
- `/improve-codebase-architecture refactor the parser boundaries while preserving its public contract`

It is available through explicit invocation and model selection for architecture work. A bare invocation produces a review. An implementation request authorizes the scoped refactor without a separate approval round.

## Common questions

**Is this a copy of Matt Pocock's skill?**

This is a self-contained Yunxing implementation informed by the [upstream architecture skill](https://github.com/mattpocock/skills/blob/7abba51febbd2ba636a1b9198192ab673f650af2/skills/engineering/improve-codebase-architecture/SKILL.md). It uses the ideas of inspecting change hotspots and simplifying module interfaces, without requiring upstream companion skills or an HTML reporting stack.

**Does it always split modules or add layers?**

No. It can consolidate closely related decisions, separate unrelated responsibilities, or recommend retaining the current design. Each recommendation needs a concrete maintenance benefit that justifies its migration cost.

**What if the project has no Git history or architecture documents?**

The agent traces representative features through the available source and tests and states the missing context. It does not invent historical reasons or require new governance documents before reviewing the code.

**Will it rewrite the whole project?**

Only the authorized scope is eligible for changes. Review-only requests stay read-only. A refactor preserves supported contracts unless the user also authorizes a migration.

## It's working if

- Findings identify actual files, dependencies, and a change that exposes the problem.
- Before and after diagrams distinguish inspected structure from the proposal.
- Recommendations explain ownership, tradeoffs, migration cost, and verification.
- Authorized changes preserve supported behavior and include affected callers and registrations.
- The report distinguishes recommendations, completed work, and unverified claims.

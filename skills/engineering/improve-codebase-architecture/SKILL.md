---
name: improve-codebase-architecture
description: "Review architecture and reduce demonstrated coupling, scattered changes, or difficult testing with scoped refactors. Use when the user requests architecture improvement, a module-boundary review, 改进代码架构, or 架构评审."
slash: true
---

# Improve Codebase Architecture

Find structural changes that make a real task easier to understand, implement, and verify. Work in the user's language. Tie recommendations to observed costs and supported behavior.

Source: Matt Pocock's [Improve Codebase Architecture](https://github.com/mattpocock/skills/blob/7abba51febbd2ba636a1b9198192ab673f650af2/skills/engineering/improve-codebase-architecture/SKILL.md). This self-contained Yunxing implementation draws on inspecting change hotspots, simplifying module interfaces, and presenting current and proposed structures visually.

## Establish the assignment

Use the user's target and constraints. A bare invocation asks for an architecture review and recommendations, not source changes. An explicit implementation request authorizes the corresponding refactor; proceed without adding a separate approval round. Respect analysis-only requests and existing decisions in the conversation.

Read repository instructions and inspect the working tree. Preserve existing changes. Consult available domain vocabulary and architecture decisions before proposing conflicting designs. Explain a conflict when new evidence warrants revisiting a decision; do not silently override it or create governance documents merely to conduct a review.

If the user names no area, inspect recent Git history to find recurring change sites, then inspect representative code and tests there. If history is unavailable or dominated by generated files or formatting, use entry points and representative feature paths instead and state the limitation. Frequency of edits is a lead, not proof of a design problem.

## Trace a concrete change through the system

Choose a representative feature, bug, or maintenance task in scope. Trace its data flow, control flow, ownership, and side effects across actual entry points and dependencies. Include configuration and discovery mechanisms where they affect the path. Read enough implementation to distinguish real dependencies from suggestive names.

Look for demonstrated friction: one domain rule repeated across layers, changes that require synchronized edits, dependencies that run in circles, responsibilities with conflicting lifecycles, or tests that require constructing unrelated systems. Record concrete files, symbols, and an example change that exposes the cost. Separate observed facts from design hypotheses.

Consider consolidating closely related decisions behind a small, stable interface when callers currently coordinate the details. Consider separating unrelated responsibilities when they have independent reasons to change. Evaluate both against the current design; merging everything and extracting every function are not goals.

For each candidate, answer:

- What becomes easier for the next maintainer, and which callers or tests demonstrate that benefit?
- Which module owns the rule or resource afterward, and how do dependency directions change?
- Does the new interface hide meaningful decisions, or merely forward the same complexity?
- Which compatibility, data, lifecycle, and operational constraints must survive?
- What is the migration cost, and could a smaller local change deliver the same benefit?

Reject speculative extension points without a present need. Prefer the smallest design that addresses the observed friction over a new layer, framework, or generalized abstraction. Retaining the current structure is a valid recommendation.

## Make the recommendation reviewable

Present the strongest candidates first rather than an exhaustive catalog. For each, include the affected files, observed problem, proposed ownership and dependency changes, practical benefit, migration steps, risks, and verification plan. Label confidence and unresolved assumptions.

Show current and proposed structure with compact Mermaid or text diagrams grounded in the inspected code. Distinguish existing relationships from proposed ones. Use arrows consistently and explain them. A self-contained HTML report is optional when requested or useful and supported by the environment; a review must not require installing a reporting stack.

Recommend a first candidate and explain why its benefit justifies its migration cost. If a choice depends on an unknown product or compatibility constraint, complete the evidence and alternatives first, then ask the specific unresolved question. If implementation is already authorized and a justified choice fits the scope, proceed with it.

## Implement only the authorized refactor

Establish the relevant baseline and identify behavior that must remain stable, including public contracts and effects beyond return values. If coverage misses a material contract, add a focused characterization or behavior check before moving its implementation. Record pre-existing failures and uncertain behavior rather than declaring all current behavior correct.

Refactor in coherent increments, preserving compatibility or an explicitly authorized migration. Update imports, registrations, configuration, documentation, and generated files through the project's established workflow. Keep unrelated cleanup and dependency upgrades outside the refactor.

Verify the affected interface and representative caller journeys after the final edits, and run required repository checks. Review the diff for lost initialization, changed error handling, resource leaks, and cycles introduced by the move. Do not rewrite expected outcomes simply to accommodate an unintended behavior change.

Report completed changes separately from recommendations, with the structural benefit, executed checks, and remaining limits. Do not claim improved performance, reliability, or coverage without the corresponding evidence.

---
name: remove-dead-unused-code
description: "Find and remove dead or unused code with evidence while preserving supported behavior. Use when the user requests dead code cleanup, unused code or dependency removal, or 删除死代码 and 清理未使用代码. Supports audit-only requests."
slash: true
---

# Remove Dead and Unused Code

Identify code with no remaining supported use, establish why it can be removed, and make small, verifiable deletions. Work in the user's language. Fewer lines are an outcome, never a quota.

Source: OpenAI's [Maintaining software with the GPT-6 family, Removing unused code](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family#removing-unused-code). This self-contained Yunxing implementation draws on the article's use of historical and runtime evidence, preservation of operational safeguards, and small, reviewable cleanups, including its discussion of stale experiments.

## Follow the requested scope

Use the supplied target or current conversation. If neither identifies a target, use the current repository. Honor audit-only requests without editing. When cleanup is authorized, investigate and implement justified removals without adding a separate approval round. Loading this skill does not authorize unrelated cleanup.

Read repository instructions and inspect the working tree before editing. Preserve existing user changes. Keep architecture redesign, feature retirement, comment cleanup, and broad test pruning outside this task unless requested.

Start with one coherent area or a small batch of independent candidates. Expand within the requested scope once the evidence and checks support the approach. A repository-wide request requires covering its entry points and reporting any areas left unexamined.

## Establish reachability and purpose

Identify the actual roots before deciding what is unused: application and service entry points, package exports, CLIs, scheduled jobs, build and release scripts, tests, plugin manifests, configuration, and directory-based discovery. Include supported platforms and build modes relevant to the target.

Use the project's existing compiler, linter, dependency analysis, reference search, and call graph tools where available. Treat their findings as candidates. A text search with no hits, zero observed coverage, an old modification date, or a passing build alone does not establish dead code.

For each candidate, check the boundaries that apply:

- Trace callers back to a supported root. Code referenced only by an unreachable group can be removed together, even when its members reference each other.
- Check dynamic imports, reflection, generated names, framework conventions, callbacks, registries, manifests, and filesystem scanning. A plugin discovered by its directory needs no source import.
- Inspect import and initialization effects before deleting an unused binding or module. Removing an unused return value does not justify removing the call that produced it.
- Treat public exports, routes, commands, extension hooks, and serialized formats as potential external contracts. No in-repository caller does not establish no external consumer; require evidence about the supported contract or explicit authorization to retire it.
- For dependencies, inspect build tools, configuration, scripts, optional integrations, and peer contracts as well as source imports. Update the existing lockfile with the project's package manager when removing a dependency.
- Use Git history and available issue, PR, configuration, or runtime evidence to understand the original purpose and whether it still applies. Historical intent and limited telemetry are supporting evidence, not universal proof of non-use.

For feature flags and experiments, distinguish an obsolete branch from an intentional kill switch, fallback, or recovery path. Verify current authoritative values and supported overrides before simplifying a branch. A default value or one environment's observations cannot justify removal across all environments. Do not change live flags or services to gather evidence.

If missing access, business intent, or external usage prevents a decision, retain that candidate and state the specific missing evidence. Continue with independent candidates whose evidence is sufficient.

## Classify, delete, and verify

Keep findings in three groups: supported for removal, needs an owner or contract decision, and insufficient evidence. For each proposed removal, record the file or symbol, original purpose, roots and references checked, evidence, expected impact, and relevant verification. Prioritize confidence and useful simplification over deletion count.

For audit-only work, return the findings and the recommended first batch. For authorized cleanup:

1. Establish the relevant baseline using existing checks where feasible. Record pre-existing failures so they are not attributed to the deletion.
2. Remove a coherent, justified batch. Update affected manifests, registrations, documentation, source definitions for generated files, and lockfiles as required by the project. Regenerate derived files through their existing workflow.
3. Run checks that exercise the affected behavior and discovery boundaries, plus required repository checks. When existing tests miss a material contract, add a focused behavior check rather than a test that repeats implementation details. Do not weaken assertions or remove coverage of surviving behavior to obtain a pass.
4. Review the final diff for lost side effects, broken entry points, unintended public changes, and unrelated edits. If a deletion introduces a regression, correct or undo that deletion while preserving other work, then rerun the affected checks.

Passing tests support the change but cannot compensate for unresolved consumers or entry points. If a decisive check is unavailable, report the unverified boundary and keep candidates that depend on it out of the deletion batch. Do not silently stop a broad cleanup after one easy batch; continue within scope or explain the remaining blocker.

## Report the result

Summarize what was removed or recommended, why the evidence supports it, checks actually executed and their results, and retained candidates with unresolved questions. Distinguish audit findings from completed edits. State any unexamined scope or unavailable runtime evidence. Finding no justified deletions is a valid result.

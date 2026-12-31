---
name: aim-higher
description: "Pursue an ambitious engineering improvement without weakening correctness. Use for /aim-higher, make this 100x faster, delete half the code without breaking anything, turn fixed bugs into property tests, or prove hidden invariants or find counterexamples. Also: 让它快 100 倍, 删掉一半代码但不破坏功能, 把修过的 Bug 变成属性测试, 找出不变量并证明或找反例."
disable-model-invocation: true
argument-hint: "[target and ambitious improvement goal]"
slash: true
---

# Aim Higher

Treat an ambitious target as a reason to question the current approach, not as permission to weaken correctness or invent results. Work in the user's language.

## Establish the target

Use the supplied target or the current conversation. If neither identifies what to improve, ask one focused question. Otherwise inspect the relevant code, callers, existing checks, and constraints before editing.

Name the desired outcome and the behavior that must stay unchanged. Treat numbers such as 100x faster or half the code as goals, not guaranteed results or quotas. Preserve public contracts, compatibility, error handling, and required features unless the user explicitly changes them. Stay within the requested scope.

## Choose the route

Use the route that matches the request. Do not turn one request into all four projects.

### Make it 100x faster

- Identify the relevant workload, input size, environment, and metric, including units.
- Use existing measurements first. A reported slow case is the baseline, not an instruction to repeat an expensive run. If there is no usable baseline, measure a small representative case before editing.
- Look for avoidable work, repeated I/O, unnecessary allocations, a better algorithm, or a simpler data flow before micro-optimizing.
- Change the bottleneck, then compare equivalent workloads under the same conditions. Report the measured improvement and its limits, including regressions in memory, latency, or correctness. Do not extrapolate a small-input result to production scale.

### Delete half the code without breaking anything

- Trace callers and supported behavior before treating code as unused. Check dynamic entry points, configuration, plugins, and generated interfaces where relevant.
- Prefer removing obsolete paths, duplication, and unnecessary abstractions over compressing syntax or moving code elsewhere.
- Preserve required behavior and migrate affected callers. Do not delete features, validation, error paths, or tests to hit a line-count target. Do not delete unrelated user work.
- Verify the affected behavior. Report what was removed and retained, and any coverage gaps. Less code is useful only if the same required behavior remains.

### Turn fixed bugs into property tests

- Use the bug history or fixes in scope. State the coverage boundary; do not claim to have covered every historical bug without inspecting them.
- Extract the general rule each bug violated, not just the one example that exposed it. Reuse the project's property-testing framework where available.
- Define valid input generators, boundary cases, and an independent oracle or meaningful invariant. Preserve minimized counterexamples as regressions.
- Keep tests deterministic and bounded. If history, tooling, or an oracle is missing, state the gap instead of claiming coverage or adding an unjustified dependency.

### Find invariants and prove them or find counterexamples

- Derive candidate invariants from contracts, state transitions, callers, and existing tests. Mark assumptions explicitly.
- Define the domain and preconditions for each claim. Use the project's proof or model-checking tooling where available and appropriate.
- Produce a proof with explicit assumptions, a concrete counterexample with reproduction steps, or an unresolved result.
- Distinguish formal proof, bounded model checking, property testing, and ordinary tests. Passing sampled inputs or a bounded search is not a universal proof. Do not claim an exhaustive inventory of hidden invariants.

## Finish with evidence

Run the narrow checks for the changed behavior and its callers after the final edit. Exercise the edge cases named in the request. For performance work, use quick representative measurements while iterating and run any requested full case only once, last.

Report the goal, changes, observed results, and remaining limits. Separate measured facts from estimates. If the target was not reached, say so and report the actual outcome. Never trade away correctness to make the headline true.

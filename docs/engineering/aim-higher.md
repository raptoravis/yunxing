## What it does

`aim-higher` turns an ambitious engineering request into scoped work with a correctness boundary and evidence. It supports four routes: make a workload much faster, remove unnecessary code without losing behavior, turn fixed bugs into property tests, or identify invariants and prove them or find counterexamples.

A target such as 100x faster challenges the current approach. It is not a promise, a deletion quota, or permission to weaken requirements.

## When to reach for it

Invoke it explicitly with a target, or after discussing the relevant code:

- `/aim-higher make this import pipeline 100x faster`
- `/aim-higher remove half the code in this parser without changing its public behavior`
- `/aim-higher turn the bugs fixed in this module into property tests`
- `/aim-higher identify this state machine's invariants and prove them or find counterexamples`

It is user-invoked only. The agent does not start broad optimization, deletion, or proof work on its own.

## Common questions

**Does it promise a 100x improvement or delete exactly half the code?**

No. It looks for structural improvements, preserves required behavior, and reports the measured outcome even when the target is not reached. Removing features or tests to meet a number is not success.

**Does every invocation run all four routes?**

No. It follows the requested route and target. Property tests and invariant discovery are separate options, not mandatory additions to a performance task.

**Are passing property tests a proof?**

No. The result distinguishes formal proof, bounded checking, sampled tests, and unresolved claims. Proof assumptions and concrete counterexamples must be explicit.

## It's working if

- The target and unchanged behavior are clear before editing.
- Changes remove unnecessary work or complexity rather than hiding it elsewhere.
- Performance claims use comparable measurements, and affected behavior is checked after the final edit.
- Proofs, counterexamples, test coverage, and unknowns are reported without overstating them.

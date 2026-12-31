---
name: principle-test-behavior-not-implementation
description: "Write, review, or revise tests around observable behavior rather than private implementation details. Use during requested test work or when tests pass despite broken behavior, fail after harmless refactors, or the user asks for 测试行为而非实现."
slash: true
---

# Test Behavior, Not Implementation

Make each test support a claim that matters to a consumer of the code. Work in the user's language. Apply this principle to the tests relevant to the current task; it does not authorize a repository-wide rewrite.

Source: [Test Behavior, Not Implementation](https://github.com/cursor/plugins/blob/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) in Cursor's pstack plugin. This self-contained Yunxing implementation draws on testing observable contracts, detecting broken behavior, and tolerating internal refactors that preserve the contract.

## Identify the contract before the assertion

Read the request, requirements, existing contracts, and relevant tests and implementation. Identify the consumer and interface: a module caller, command invoker, API client, UI user, or downstream system. Unit tests through a module's supported interface are appropriate; behavior testing does not require turning every test into an end-to-end test.

State the starting conditions, action, and expected observation. Derive expected results from the requirement, an independently specified example, or a trusted oracle. Do not compute the expected answer by calling the same implementation being checked or assert only against objects the test constructed without exercising the subject.

Relevant observations include return values, readable state, caller-visible errors, and externally visible effects. Choose the smallest interface that exposes the contract under test. Do not export a private helper solely to make an assertion convenient.

## Check whether the test distinguishes success from failure

Ask both questions:

- If the promised outcome were wrong, missing, duplicated, or delivered to the wrong recipient, would this test fail?
- If the implementation were reorganized while preserving the contract, would this test still pass?

Use the answers to identify loose assertions and coupling to private helpers, intermediate objects, storage layout, or internal call order. A call count or order can be a legitimate assertion when it is itself a protocol, resource, or delivery guarantee; explain that contract rather than banning such assertions categorically.

For example, if Pause preserves a timer's elapsed value and Stop resets it, checking that both stop advancing misses the distinction. Check the value retained after Pause and the zero value after Stop, then advance a controlled clock to verify that neither keeps running.

Exercise meaningful state transitions and boundary cases. For a suppression or rejection rule, include an allowed case where the operation actually occurs, so an implementation that always does nothing cannot satisfy the suite. Assert stable error types, codes, or fields that callers rely on; assert exact wording only when wording is part of the contract.

## Keep substitutes at the boundary they represent

Reuse the project's existing test runner and fixtures. Control time, randomness, and external systems when necessary for deterministic, isolated tests. A fake should provide inputs or record effects while the real subject executes the behavior being checked.

Avoid mocking away the very interaction the test claims to verify. Checking a request recorded by an outbound transport fake can establish what the subject sent; it cannot establish that a remote service accepted it or that a full workflow succeeded. Use the relevant integration surface when that broader claim is required and authorized.

For snapshots, select stable, contract-relevant output and inspect changes. Regenerating a snapshot without checking the intended outcome cannot establish correctness. Prefer explicit assertions when they reveal the requirement more clearly.

## Change and verify within scope

For review-only work, report the claim each questionable test fails to establish and a concrete replacement check without editing. For authorized test changes, strengthen or replace the affected assertions while retaining coverage of supported behavior. Delete a test only when its useful claim is covered elsewhere or no supported contract remains, and explain which applies.

When the task includes a bug fix, reproduce the contract failure before the fix where feasible, then rerun the check against the final implementation. A newly strengthened test may expose an existing bug; report it and fix it only within the task's authorization. Do not weaken the expectation to fit the bug.

For high-impact or suspicious checks, use a small, reversible local mutation or an existing mutation tool when practical to demonstrate that the intended wrong behavior is detected. A failure caused only by broken syntax or unrelated setup does not demonstrate sensitivity to the behavior. Restore the mutation without overwriting user changes and rerun against the final state. Do not introduce mutation tooling or a full mutation campaign for every test.

Run the focused tests and required project checks. Report actual pass and fail observations, pre-existing failures, and unavailable checks. Distinguish an imagined counterexample from an executed mutation, and a component contract check from a verified integration. Neither test count nor a coverage percentage establishes test quality on its own.

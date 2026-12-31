## What it does

`principle-test-behavior-not-implementation` helps write, review, and revise tests so their assertions establish an observable contract. It looks for checks that miss wrong behavior or break when private implementation details change.

The consumer can be a caller of a small module, an API client, a command user, or a person using a UI. The skill chooses the smallest useful interface and keeps the scope of its claims explicit.

## When to reach for it

Use it while working on tests or when a passing suite does not match actual behavior:

- `/principle-test-behavior-not-implementation review the timer tests without editing`
- `/principle-test-behavior-not-implementation replace helper-call assertions with public contract checks`
- `/principle-test-behavior-not-implementation add regression coverage distinguishing Pause from Stop`

The agent can also select it during test work already requested in conversation. Applying the principle to one change does not start a repository-wide test rewrite.

## Common questions

**Where does this principle come from?**

This is a self-contained Yunxing implementation informed by the [upstream testing principle](https://github.com/cursor/plugins/blob/3f7f415a493a0d5d42c8a178469f0146e8e7f6a1/pstack/skills/principle-test-behavior-not-implementation/SKILL.md). Its central check is whether a test detects incorrect observable behavior and tolerates an internal refactor that preserves the contract.

**Does it require end-to-end tests for everything?**

No. A focused module test can verify its caller-facing contract. Integration and end-to-end checks are needed when the claimed outcome crosses those boundaries.

**Are mocks, call counts, snapshots, or exact error messages forbidden?**

No. Their value depends on the contract. An outbound request can be an observable effect, and a delivery count can be a requirement. A mock of a private helper usually checks an implementation choice. Exact error wording belongs in an assertion when consumers are promised that wording.

**Will it delete weak tests automatically?**

Review-only work produces findings. Authorized changes prefer stronger or replacement checks. Deletion requires identifying where the useful contract remains covered or why the contract no longer applies.

**Does every test need mutation testing?**

No. A small local mutation can help verify a high-impact assertion. If the agent only reasons about a possible mutation, it labels that as reasoning rather than claiming an executed check.

## It's working if

- Expected outcomes come from requirements or an independent oracle.
- Tests exercise the subject and would detect relevant wrong or missing effects.
- Assertions tolerate internal changes that preserve the supported contract.
- Substitutes do not erase the interaction that the test claims to verify.
- Results distinguish actual runs, hypothetical counterexamples, and integration limits.

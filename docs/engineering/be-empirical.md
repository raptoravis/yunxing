## What it does

`be-empirical` asks the agent to support a claim with actual observations or measurements. It turns the user's expected outcome into a concrete check, runs the relevant sequence, and distinguishes what was verified from what remains unknown.

It verifies the outcome, not just a nearby success signal. If an avatar reverts after signing in again, seeing a save notification does not prove the problem is fixed.

## When to reach for it

Invoke it explicitly after a claim, a fix, or a proposed verification:

- `/be-empirical prove this fix works after a fresh sign-in`
- `/be-empirical verify the exported file opens with the expected data`
- `/be-empirical measure whether this implementation is actually faster`

It is user-invoked only. You can also supply the claim through the preceding conversation.

## Common questions

**Is a passing test or screenshot enough?**

Only when it directly checks the claim. A unit test can prove a scoped component result, but not an external integration it mocks. A screenshot taken before the failing step does not verify the complete workflow.

**Will it sign me out or change production data to get proof?**

Not without permission. It prefers authorized test sessions and isolated data. When decisive evidence would require unavailable access or an unauthorized action, it reports that limit instead of claiming success.

**Will it repeat an expensive reported failure?**

Not just to confirm it. The report is evidence. If the cause is unclear, the agent reproduces a minimal relevant case once. Measurements use small representative inputs where possible, with any requested full run left until the end.

**Does empirical evidence establish a formal proof?**

No. The verdict applies to the tested conditions. Measurements and passing examples are not universal proofs.

## It's working if

- The check includes the exact sequence or boundary condition the user cares about.
- Evidence comes from the real surface and final state rather than a fabricated success signal.
- The report states the claim, executed check, observation, verdict, and relevant limits.
- Missing evidence is labeled not verified, not silently treated as success.

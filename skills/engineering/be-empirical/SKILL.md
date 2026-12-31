---
name: be-empirical
description: "Verify a claim with direct observation and measured results instead of assumptions. Use for /be-empirical, be empirical, prove empirically, show evidence, verify it really works, 让 AI 拿出证据, 用实际结果证明, or 实证验证."
disable-model-invocation: true
argument-hint: "[claim, fix, or workflow to verify]"
slash: true
---

# Be Empirical

Turn the claim in the current task into an observable check, run it, and report only what the result supports. Work in the user's language.

## 1. Define what would count as evidence

Use the supplied claim or the current conversation. If no claim or target is identifiable, ask one focused question.

State the user-visible outcome, starting state, action sequence, and expected observation. Include the exact condition the user reported, especially a reload, restart, sign-out, new session, different input, or boundary case. Do not replace it with an easier nearby claim.

Distinguish the claim from its explanation. A successful API response, clean build, passing unit test, or source inspection may explain behavior without proving the full user outcome.

## 2. Choose the smallest faithful check

- Reuse the project's existing tests, tools, and verification skills. Test the actual surface: a browser for a web flow, a PTY for terminal interaction, or the real API or CLI for its contract.
- Prefer an isolated local or test environment. Use authorized accounts and data. Do not change production data, make purchases, sign out the user's active session, or perform destructive actions merely to gather evidence without permission.
- Keep measurements comparable: record input, environment, units, and the baseline when relevant. Label estimates as estimates.
- Use a mock only to check a scoped component contract. It cannot prove an unobserved external integration or end-to-end workflow.

## 3. Observe the relevant sequence

A user-reported failure is evidence; do not repeat it just to confirm the report. If its cause is unclear, reproduce the smallest relevant case once before changing anything. Preserve the failing observation when available.

For a fix, finish editing before the final verification. Exercise the same sequence and all explicitly named edge cases against the final state. If authorized to fix the problem, correct its cause and rerun the relevant checks after the last edit. A verification-only request does not authorize unrelated changes.

Persistence claims require crossing the persistence boundary. For example, after changing an avatar, a save notification is insufficient if the report says it reverts after sign-in. In an authorized test session, save it, sign out, sign in again, and inspect the avatar. Reloading alone does not test a fresh sign-in.

Observe real state. Do not inject a success message, change stored application state, or substitute fixtures to make a workflow appear successful. Keep credentials and personal data out of captured evidence.

## 4. Report the verdict and limits

Give a concise result in this shape:

- **Claim:** the outcome being checked.
- **Check:** the actual command or action sequence, relevant environment, and input.
- **Observation:** concrete output, measurement, or observed state, with an evidence location when available.
- **Verdict:** supported for the tested conditions, contradicted, or not verified.
- **Limits:** untested conditions, missing access, or unavailable runtime, only when relevant.

Never label a planned command as executed, a screenshot of an intermediate step as end-to-end proof, or passing examples as a formal proof. If access or tooling prevents the decisive check, report the narrower observation and the missing evidence. Do not claim completion on its strength.

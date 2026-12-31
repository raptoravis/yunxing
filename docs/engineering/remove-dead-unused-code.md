## What it does

`remove-dead-unused-code` finds code or dependencies with no remaining supported use, gathers evidence, and removes justified candidates in small batches while preserving behavior. It supports both audit-only reports and authorized cleanup.

It starts from actual entry points and checks dynamic loading, plugin discovery, initialization effects, public contracts, and relevant history. Search results and coverage reports identify candidates; they do not establish that a deletion is safe on their own.

## When to reach for it

Use it when you want to identify or remove dead code, unused modules, or unused dependencies:

- `/remove-dead-unused-code audit this repository without editing files`
- `/remove-dead-unused-code remove unused internal helpers in the parser`
- `/remove-dead-unused-code clean up unused dependencies and verify the build`

The agent can also select it when you request this kind of cleanup in conversation. An audit-only request stays read-only. A cleanup request authorizes justified edits within its scope without a separate approval round.

## Common questions

**What is the source of this workflow?**

This is a self-contained Yunxing implementation informed by OpenAI's [Maintaining software with the GPT-6 family, Removing unused code](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family#removing-unused-code). It draws on the article's approach of gathering historical and runtime evidence before deletion, preserving operational safeguards, and starting with small, reviewable changes. The treatment of feature flags and kill switches also draws on the article's discussion of stale experiments.

**Does no reference mean a file is unused?**

No. Frameworks and plugins may discover files through naming conventions, configuration, registries, or directory scanning. A public export may have consumers outside the repository. The agent checks the applicable entry points before proposing deletion.

**Can it remove a group of files that only reference each other?**

Yes, if the group is unreachable from supported entry points and has no remaining contract or side effect that must be preserved. Internal references within that group do not make it reachable.

**What happens when production data or business context is missing?**

The agent retains candidates that depend on the missing evidence and reports the specific question. It can continue with independent, well-supported removals. It does not change live configuration to make a path appear unused.

**Does it delete old comments, weak tests, or disabled flags automatically?**

No. Those are not evidence of dead code. An operational fallback or kill switch can remain useful even when rarely exercised. Retiring supported features or contracts requires the corresponding authorization.

**Is a passing test suite enough?**

No. Tests support reachability and contract evidence. The agent checks affected behavior, records pre-existing failures and unavailable checks, and preserves tests of surviving behavior.

## It's working if

- Each deletion has evidence tied to the relevant roots, consumers, and original purpose.
- Dynamic discovery, public contracts, and initialization effects are checked where applicable.
- Changes stay within the requested scope and include required registration or metadata updates.
- The report distinguishes completed removals, actual check results, and retained candidates with missing evidence.
- Audit-only work leaves files unchanged, and cleanup does not stop at a report when justified edits are authorized.

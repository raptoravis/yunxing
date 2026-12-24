## What it does

`maintain-verification-skill` runs an upkeep audit on an existing project-local verification skill (typically created by `/create-verification-skill`) and its feature map. It cleans up the feature map index, fans out parallel read-only source readers to spot doc drift per feature, reconciles overlapping flows, drives every mapped feature live under strict health-check and cleanup invariants, and classifies every discrepancy as doc drift, a harness gap, or a product regression.

Each run ends with one explicit outcome: `clean` (no PR), `changed` (at most one PR of proven verification-skill fixes), or `blocked` (exact blocker reported).

## When to reach for it

Type `/maintain-verification-skill` periodically or after meaningful product changes when you want to verify that your project's `verify-<app>` skill and feature map still match reality. It is user-invoked only, so the agent runs it only when you ask.

If the project does not have a verification skill yet, start with `/create-verification-skill`.

## Common questions

**Will it modify application source code?**

No. Edit scope is strictly limited to the verification skill's own directory (`SKILL.md`, `features/`, and its harness scripts). Real product regressions are reported to you instead of being papered over in docs or patched in the same PR.

**Why does it run a live pass even if source inspection looks clean?**

Source reading catches obvious drift, but only a live run proves that launch, doctor checks, selectors or CLI flags, evidence capture, and cleanup still work end to end.

**What happens when a feature requires auth or external state that is unavailable?**

It marks that feature `verified-unreachable` along with the exact unmet prerequisite and attempted route, and updates the feature map if that prerequisite was undocumented.

## It's working if

- Every feature file gets both source coverage and a live verification attempt (or an explicit `verified-unreachable` record with concrete prerequisites).
- Product code remains untouched; any PR edits only the verification skill directory and re-proves harness fixes live before shipping.
- The final report states the outcome (`clean`, `changed`, or `blocked`), features covered, confirmed drift, and any product gaps found.

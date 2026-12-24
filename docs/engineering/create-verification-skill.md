## What it does

`create-verification-skill` interviews your repository (not you) and generates a project-local verification skill (`verify-<app>/`) plus an initial feature map (`features/README.md` and one file per key user-facing feature). The generated skill gives future agents a concrete, repeatable recipe to launch the real app, verify instance health with a doctor check, drive user flows, capture proof artifacts, and clean up without deleting the evidence.

Before handing anything over, it runs the generated skill end to end once against one mapped feature so the result is a verified deliverable rather than an untested draft.

## When to reach for it

Type `/create-verification-skill` when a repository lacks a scripted way for agents to prove real UI, CLI, TUI, desktop, or service behavior from a user's point of view. It is user-invoked only, so the agent will not generate a verification skill on its own.

Once the project has a verification skill and feature map, use `/maintain-verification-skill` to keep them aligned as the app evolves.

## Common questions

**Where does the generated skill get written?**

It writes to the repository's project-local skills directory (`.claude/skills/verify-<app>/`, `.cursor/skills/verify-<app>/`, or `.agents/skills/verify-<app>/`), matching whichever convention the repo or active harness already uses.

**How is it different from `playwright-tester`?**

`playwright-tester` writes persistent Playwright `.spec.ts` browser tests. `create-verification-skill` works across any surface (web, CLI, TUI, API, desktop, mobile) and produces an agent-facing control skill with launch, doctor, drive, evidence, cleanup, and a maintained feature map.

**Does it edit product code?**

Only if the checkout fails to build or start as-is and fixing that is required before generating a working verification flow; otherwise it stays focused on the verification skill and its feature map.

## It's working if

- A self-contained `verify-<app>/SKILL.md` with Launch, Doctor, Drive, Evidence, Cleanup, and Helpers sections lands in the project's local skills directory.
- A `features/README.md` index and 3 to 5 user-POV feature files follow the four-section contract (`Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, `Gotchas`).
- At least one mapped feature was launched, health-checked, driven live, and cleaned up, with proof artifacts still present after teardown.

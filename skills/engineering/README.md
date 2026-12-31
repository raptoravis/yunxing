# Engineering

Skills for daily code work.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[aim-higher](./aim-higher/SKILL.md)**: Pursue bold engineering goals: faster code, less code, property tests from bugs, or explicit invariants with proofs or counterexamples, without weakening correctness.
- **[be-empirical](./be-empirical/SKILL.md)**: Verify claims through direct observation and measured results, including the exact workflow and boundary conditions the user reported.
- **[new-raw](./new-raw/SKILL.md)**: Capture a raw requirement exactly as given, with no clarification, alignment, or dialogue. Creates a GitHub or GitLab issue so you can paste images, or a local Markdown file as fallback.
- **[vision](./vision/SKILL.md)**: Send an image to a configured external vision provider when native vision is not available or not sufficient.
- **[playwright-tester](./playwright-tester/SKILL.md)**: Automated UI testing with Playwright's native runner: explicitly invoked, writes persistent `.spec.ts` regression tests, runs them at zero AI tokens, and fixes failures.
- **[create-verification-skill](./create-verification-skill/SKILL.md)**: Generate a project-local verification skill and feature map that launch, drive, and prove real app behavior across any language, framework, or platform.
- **[maintain-verification-skill](./maintain-verification-skill/SKILL.md)**: Audit and update a project's verification skill and feature map through parallel source inspection and a live verification pass.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**: Review architectural friction with concrete evidence and diagrams, then carry out authorized refactors while preserving supported behavior.
- **[principle-test-behavior-not-implementation](./principle-test-behavior-not-implementation/SKILL.md)**: Write and review tests that detect broken observable behavior while tolerating changes to private implementation details.
- **[remove-dead-unused-code](./remove-dead-unused-code/SKILL.md)**: Find and remove dead or unused code with evidence, preserving supported behavior and checking affected entry points.
- **[report-from-commits](./report-from-commits/SKILL.md)**: Turn git history since an exact date into a copy-pastable, non-technical report grouped by feature, in Chinese.

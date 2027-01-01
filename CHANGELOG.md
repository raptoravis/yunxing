# yunxing

## 2.5.0

### Minor Changes

- Add the user-invoked `cpm` skill to commit and push the current branch, then merge and push the remote default branch when working on a feature branch or worktree. Include documentation and registration across the supported plugin harnesses.

## 2.4.0

### Minor Changes

- Add three model-invoked engineering skills: `improve-codebase-architecture` for evidence-based architecture reviews and scoped refactors, `principle-test-behavior-not-implementation` for tests of observable contracts, and `remove-dead-unused-code` for verified cleanup. Include documentation and registration across all supported plugin harnesses.

## 2.3.0

### Minor Changes

- Add the user-invoked aim-higher and be-empirical skills for ambitious engineering improvements and evidence-based verification. Expand in-your-own-words to separate goals from proposed solutions and surface assumptions before implementation.

## 2.2.0

### Minor Changes

- Add three user-invoked skills adapted from `cursor/plugins` (`pstack`): `create-verification-skill` and `maintain-verification-skill` under `engineering/`, plus `in-your-own-words` under `productivity/`, with Chinese trigger descriptions, inlined multi-harness dependency paths, docs pages, and full plugin manifest registration.

## 2.1.0

### Minor Changes

- Make `playwright-tester` user-invoked: it now runs only on an explicit `/playwright-tester` invocation or an explicit test intent, instead of the model auto-triggering it.

## 2.0.0

### Major Changes

- Remove every inherited skill and every document, manifest entry, install path, workflow, and piece of branding that referred to it. The repo now ships only its own skills: `new-raw`, `vision`, `report-from-commits`, `playwright-tester`, and `cap`. The retained skills no longer reference removed skills, and plugin manifests, docs pages, tests, and CI are rebuilt around this reduced set. Earlier release notes remain available in the git history and tags.

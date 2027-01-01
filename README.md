# Yunxing Skills

Agent skills for real engineering, maintained by [raptoravis](https://github.com/raptoravis). They are small, composable, and designed to work with any model.

## Installation

A plugin updates itself. Pick one harness below.

<details>
<summary><strong>Claude Code</strong></summary>

Inside Claude Code:

```
/plugin marketplace add raptoravis/yunxing
/plugin install yunxing@yunxing
```

Or from your shell:

```bash
claude plugin marketplace add raptoravis/yunxing
claude plugin install yunxing@yunxing
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add raptoravis/yunxing
codex plugin add yunxing@yunxing
```

</details>

<details>
<summary><strong>Cursor</strong></summary>

Add this repository as a plugin marketplace in Cursor and install `yunxing` from it. The marketplace manifest is [`.cursor-plugin/marketplace.json`](./.cursor-plugin/marketplace.json).

</details>

<details>
<summary><strong>Grok Build</strong></summary>

Add this repository as a plugin marketplace in Grok Build and install `yunxing` from it. The marketplace manifest is [`.grok-plugin/marketplace.json`](./.grok-plugin/marketplace.json).

</details>

<details>
<summary><strong>GitHub Copilot</strong> (CLI and VS Code)</summary>

```bash
copilot plugin marketplace add raptoravis/yunxing
copilot plugin install yunxing@yunxing
```

Then, once, add to `~/.copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "raptoravis": { "source": { "source": "github", "repo": "raptoravis/yunxing" }, "autoUpdate": true }
  }
}
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/raptoravis/yunxing`. It updates daily.

</details>

<details>
<summary><strong>Gemini CLI</strong> (manual updates)</summary>

```bash
gemini skills install https://github.com/raptoravis/yunxing.git --path skills/engineering
gemini skills install https://github.com/raptoravis/yunxing.git --path skills/productivity
```

Re-run both commands to update.

</details>

<details>
<summary><strong>OpenCode</strong></summary>

```bash
opencode plugin --global "yunxing@git+https://github.com/raptoravis/yunxing.git"
```

</details>

<details>
<summary><strong>DeepSeek Harness (dsh)</strong></summary>

```bash
# One install per profile: a profile without the bundle serves that session no yunxing skills.
for profile in "${DSH_HOME:-$HOME/.dsh}"/profiles/*/; do
  [ -f "${profile}package.json" ] || continue
  dsh plugin --profile "$(basename "$profile")" add github:raptoravis/yunxing
done
```

The bundle registers `skills/engineering` and `skills/productivity` as an isolated skill provider. Pin a release with `github:raptoravis/yunxing#vX.Y.Z`, and run the command again after creating a new profile. See [`.dsh/INSTALL.md`](./.dsh/INSTALL.md) for details.

</details>

<details>
<summary><strong>For tinkerers and other agents</strong></summary>

Use the skills.sh installer on any Agent Skills-compatible harness:

```bash
npx skills@latest add raptoravis/yunxing
```

Pick the skills you want and which coding agents to install them on.

</details>

## Skills

### Engineering

**User-invoked**

- **[aim-higher](./skills/engineering/aim-higher/SKILL.md)**: Pursue bold engineering goals: faster code, less code, property tests from bugs, or explicit invariants with proofs or counterexamples, without weakening correctness.
- **[be-empirical](./skills/engineering/be-empirical/SKILL.md)**: Verify claims through direct observation and measured results, including the exact workflow and boundary conditions the user reported.
- **[new-raw](./skills/engineering/new-raw/SKILL.md)**: Capture a raw requirement exactly as given, with no clarification or dialogue. Files it as a GitHub or GitLab issue when the matching CLI is available, otherwise as a local Markdown file.
- **[vision](./skills/engineering/vision/SKILL.md)**: Send an image to a configured external vision provider when native vision is not available or not sufficient.
- **[playwright-tester](./skills/engineering/playwright-tester/SKILL.md)**: Automated UI testing with Playwright's native runner: explicitly invoked, writes persistent `.spec.ts` regression tests, runs them at zero AI tokens, and fixes failures.
- **[create-verification-skill](./skills/engineering/create-verification-skill/SKILL.md)**: Generate a project-local verification skill and feature map that launch, drive, and prove real app behavior across any language, framework, or platform.
- **[maintain-verification-skill](./skills/engineering/maintain-verification-skill/SKILL.md)**: Audit and update a project's verification skill and feature map through parallel source inspection and a live verification pass.

**Model-invoked**

- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: Review architectural friction with concrete evidence and diagrams, then carry out authorized refactors while preserving supported behavior.
- **[principle-test-behavior-not-implementation](./skills/engineering/principle-test-behavior-not-implementation/SKILL.md)**: Write and review tests that detect broken observable behavior while tolerating changes to private implementation details.
- **[remove-dead-unused-code](./skills/engineering/remove-dead-unused-code/SKILL.md)**: Find and remove dead or unused code with evidence, preserving supported behavior and checking affected entry points.
- **[report-from-commits](./skills/engineering/report-from-commits/SKILL.md)**: Turn git history since an exact date into a copy-pastable, non-technical report grouped by feature, in Chinese.

### Productivity

**User-invoked**

- **[cap](./skills/productivity/cap/SKILL.md)**: Commit all changes, push, and walk through pull, merge, resolve, and push again when the remote is ahead.
- **[cpm](./skills/productivity/cpm/SKILL.md)**: Commit and push the current branch, then merge it into the default branch when working on a feature branch or worktree.
- **[in-your-own-words](./skills/productivity/in-your-own-words/SKILL.md)**: Restate your goals and underlying problem, separate outcomes from proposed solutions, and surface assumptions before implementation.

## Documentation

Each skill has a human-facing page under [`docs/`](./docs/):

- [aim-higher](./docs/engineering/aim-higher.md)
- [be-empirical](./docs/engineering/be-empirical.md)
- [new-raw](./docs/engineering/new-raw.md)
- [vision](./docs/engineering/vision.md)
- [improve-codebase-architecture](./docs/engineering/improve-codebase-architecture.md)
- [principle-test-behavior-not-implementation](./docs/engineering/principle-test-behavior-not-implementation.md)
- [remove-dead-unused-code](./docs/engineering/remove-dead-unused-code.md)
- [report-from-commits](./docs/engineering/report-from-commits.md)
- [playwright-tester](./docs/engineering/playwright-tester.md)
- [create-verification-skill](./docs/engineering/create-verification-skill.md)
- [maintain-verification-skill](./docs/engineering/maintain-verification-skill.md)
- [cap](./docs/productivity/cap.md)
- [cpm](./docs/productivity/cpm.md)
- [in-your-own-words](./docs/productivity/in-your-own-words.md)

## License

MIT. See [LICENSE](./LICENSE).

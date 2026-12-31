## What it does

`in-your-own-words` asks the agent to restate, in its own words and your language, what it believes your goals are and what problem you are trying to solve. It separates the desired outcome from a proposed solution, preserves stated constraints, and labels uncertain interpretations as assumptions. Mismatches in framing, scope, or assumptions surface before code or a plan gets built on the wrong premise.

## When to reach for it

Type `/in-your-own-words` right after explaining a non-trivial requirement, architecture change, or debugging goal, or whenever a conversation feels slightly misaligned. It is user-invoked only, so the agent will not pause to paraphrase on its own.

## Common questions

**Why not just ask "do you understand?"**

Asking "do you understand?" usually produces a polite "yes" even when the mental models diverge. Having the agent restate the goals and underlying problem in its own words makes hidden misunderstandings visible right away.

**Does it start implementing or planning after restating?**

No. Its only job is to reflect its understanding of your goals and problem so you can confirm or correct course before moving forward. It does not inspect the repository, run commands, or edit files. It asks at most one focused question if a material ambiguity remains.

**What if my suggested solution is not the real goal?**

The restatement separates them. "Make the homepage simpler" might mean helping new users find the create-project button, not removing features. The agent must use the context to make that distinction and label guesses rather than treating them as facts.

## It's working if

- The reply restates both your goals and the underlying problem without copying your prompt verbatim.
- The desired outcome is distinct from the proposed implementation, and stated constraints are preserved.
- Ambiguities or wrong assumptions become obvious enough to correct in one short turn.
- No files are edited and no implementation starts until you confirm.

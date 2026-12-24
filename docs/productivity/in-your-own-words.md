## What it does

`in-your-own-words` asks the agent to restate, in its own words, what it believes your goals are and what problem you are trying to solve. Because it forces a paraphrase rather than parroting your prompt back, mismatches in framing, scope, or assumptions surface immediately before any code or plan gets built on the wrong premise.

## When to reach for it

Type `/in-your-own-words` right after explaining a non-trivial requirement, architecture change, or debugging goal, or whenever a conversation feels slightly misaligned. It is user-invoked only, so the agent will not pause to paraphrase on its own.

## Common questions

**Why not just ask "do you understand?"**

Asking "do you understand?" usually produces a polite "yes" even when the mental models diverge. Having the agent restate the goals and underlying problem in its own words makes hidden misunderstandings visible right away.

**Does it start implementing or planning after restating?**

No. Its only job is to reflect its understanding of your goals and problem so you can confirm or correct course before moving forward.

## It's working if

- The reply restates both your goals and the underlying problem without copying your prompt verbatim.
- Ambiguities or wrong assumptions become obvious enough to correct in one short turn.
- No files are edited and no implementation starts until you confirm.

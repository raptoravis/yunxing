---
name: in-your-own-words
description: "Restate in your own words what you think the user's goals are and what problem they're trying to solve. Use for /in-your-own-words, or when asked \"用你自己的话复述\", \"用你的话说一遍\", \"复述一下我的需求和目标\", or \"确认一下你理解的对不对\"."
disable-model-invocation: true
slash: true
---

# In Your Own Words

Restate in your own words what you think the user's goals are and what problem they're trying to solve. Use the current conversation and reply in the user's language. This is an alignment checkpoint, not permission to plan or implement.

## Reflect the intent

Give a short restatement covering:

- **Goal:** the outcome the user wants and what success would look like.
- **Problem:** the obstacle or pain they are trying to remove, not just the requested implementation.
- **Boundaries:** important constraints and behavior that must remain unchanged, when the user has supplied them.

Distinguish the user's proposed solution from the underlying need. Do not copy the prompt verbatim, invent motives, or turn a vague phrase into an unspoken scope change. Mark uncertain interpretations as assumptions rather than facts.

For example, "make the homepage simpler" does not necessarily mean deleting half its features. If the conversation says new users cannot find the create-project button, reflect that discoverability problem instead. If it does not, present that explanation only as a possibility, not as the user's confirmed intent.

## Stop at the checkpoint

If a material ambiguity could change the outcome, ask at most one focused question. Otherwise finish after the restatement so the user can correct it. If there is no requirement in the conversation, ask the user to describe it rather than inventing one.

Do not inspect the repository, run commands, edit files, or begin designing a solution as part of this skill. Wait for the user's next instruction before proceeding.

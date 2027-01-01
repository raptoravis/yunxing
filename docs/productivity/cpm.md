## What it does

`cpm` commits and pushes the current branch, handles a remote-ahead push as `cap` does, then merges a feature branch into `origin`'s default branch and pushes that branch. On the default branch, it ends after the commit and push.

## When to reach for it

Invoke `/cpm` when work on a branch or in a worktree is ready to land on the main branch. The skill is user-invoked and does not run automatically. Use `/cap` when you only want to commit and push the current branch.

## Common questions

**What if the default branch is checked out in another worktree?**

The merge can happen in a clean worktree or a temporary detached worktree. It does not require switching the source worktree's branch or discarding another worktree's changes.

**What if either remote branch moves during the operation?**

The skill integrates the remote commits, resolves conflicts by intent, checks the result, and retries the push. It does not force-push. If a local default branch has unpublished commits, it stops rather than excluding them silently.

## It's working if

- The source branch's changes are committed and pushed.
- A non-default source branch is merged into the remote default branch and that branch is pushed.
- Conflicts are resolved and checked, with no unrelated worktree changes discarded.

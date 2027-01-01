---
name: cpm
description: Commit and push the current branch, then merge it into the remote default branch when working on a feature branch or worktree.
disable-model-invocation: true
slash: true
---

# cpm: commit, push, merge

Complete the `cap` commit-and-push workflow, then merge a non-default current branch into the remote default branch and push the result. A worktree on the default branch only needs the commit-and-push workflow.

## 1. Inspect the repository

Run `git status`, `git diff --stat`, `git diff --cached --stat`, `git branch --show-current`, and `git worktree list --porcelain`. Identify the default branch of `origin` from `refs/remotes/origin/HEAD`, or query the remote's HEAD when that ref is missing. Do not guess between `main` and `master`. Stop and explain if HEAD is detached, the default branch is ambiguous, or a merge or rebase is already in progress.

Review the changes before staging. If there is nothing to commit, skip the commit and continue only when the current branch has commits to push or merge.

## 2. Commit and push the current branch

Stage all tracked and untracked changes with `git add -A`. If anything is staged, commit it:

- **Under omp** (the system prompt identifies you as omp's coding assistant): run `omp commit --no-changelog` so its configured commit model writes the message.
- **Otherwise**: write a concise, single-line message in the repository's prevailing style based on `git diff --cached`, then run `git commit -m "<message>"`. If the change is too broad for one line, ask the user for a message.

Push with `git push origin <current-branch>`. If the remote branch is ahead, pull and integrate it using the repository's configured merge or rebase preference, resolve conflicts by understanding both sides' intent, run the relevant project checks, finish the merge or rebase, and retry the push. Never force-push.

If the current branch is the default branch, report the pushed commit and finish.

## 3. Merge into the default branch

Fetch `origin` and check the default branch's current remote tip. If the source branch is already an ancestor of `origin/<default-branch>`, report that it is already merged and finish. If a local default branch has unpublished commits, stop and report them rather than silently leaving them out of the merge.

Use a clean worktree for the default branch when one is available. Otherwise create a temporary detached worktree at `origin/<default-branch>` so the source worktree and any dirty default-branch worktree remain untouched. Bring the merge worktree up to the latest `origin/<default-branch>` without discarding local commits, then run `git merge <current-branch>`. A fast-forward is fine. Resolve conflicts by reading both sides and their commits, and preserve both intents where possible. Complete the merge and run the project's relevant checks before pushing.

Push the merged result to `origin/<default-branch>`; from a detached worktree, use `git push origin HEAD:refs/heads/<default-branch>`. If the push is rejected because the remote moved, fetch it, integrate the new remote commits into the merge worktree, resolve and validate any conflicts, then retry. Never force-push. Clean up a temporary worktree after success; leave it in place and report its path if a conflict cannot be resolved safely.

Update a local default branch by fast-forward when it can be done without disturbing another worktree. Report the source and default branch commit hashes, pushed branches, and any local default branch left behind the remote.

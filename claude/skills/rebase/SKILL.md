---
name: rebase
description: >
  Rebase the current branch onto the latest version of its base branch,
  resolve any conflicts, then force push. Use when Laura says "/rebase",
  "rebase", "rebase against main" or "rebase and repush".
user-invocable: true
---

# Rebase

Bring the branch up to date with the latest `origin/<base>`, resolve
conflicts, and push with `--force-with-lease`.

## Find the branch

Work on the branch Laura means: the one named in her message, otherwise the one
from the current piece of work in this session, otherwise the current branch.
If that branch is the repo's default branch, stop and say so.

Find its worktree with `git -C <repo> worktree list` and run every git command
against it with `git -C <worktree path>`.

## Check before rewriting

1. `git -C <wt> status --porcelain`. If anything is uncommitted, stop and ask
   Laura what to do with it. Do not stash or commit it yourself.
2. Work out the base branch: `gh pr view --json baseRefName --jq .baseRefName`
   from the worktree (`env -C <wt> gh ...`). For a stacked PR this is the
   branch below it. With no PR, use the remote's default branch:
   `git -C <wt> symbolic-ref --short refs/remotes/origin/HEAD`, minus the
   `origin/` prefix. If that fails, run `git -C <wt> remote set-head origin -a`
   and try again.
3. `git -C <wt> fetch origin <base> <branch>`.
4. If `origin/<branch>` has commits that are not in the local branch
   (`git -C <wt> log --oneline HEAD..origin/<branch>`), stop and show them.
   Someone else pushed, and a force push would throw their work away.
5. If `git -C <wt> merge-base --is-ancestor origin/<base> HEAD` succeeds, the
   branch is already up to date. Say so and stop.
6. Note the current head (`git -C <wt> rev-parse HEAD`) for comparing later.

## Rebase

```
git -C <wt> rebase origin/<base>
```

Do not autosquash. Fixup commits stay as they are; `/repush` handles those.

If the base of a stacked PR was itself rebased or squash-merged, a plain rebase
replays the lower branch's commits too. In that case use
`git -C <wt> rebase --onto origin/<base> <old base commit>` so only this
branch's commits move, and say which old base commit was used.

### Conflicts

For each stop:

1. Read the conflicted files and the commit being replayed
   (`git -C <wt> show REBASE_HEAD`) to understand what each side intended.
2. Resolve so the result keeps the change from `origin/<base>` and still does
   what this branch's commit set out to do. Do not drop either side to make the
   conflict go away.
3. Regenerate generated files rather than hand-merging them: lockfiles
   (`go.sum`, `.terraform.lock.hcl`, `Gemfile.lock`), generated code and the
   like. Use the tool that owns the file.
4. `git -C <wt> add` the files, then
   `GIT_EDITOR=true git -C <wt> rebase --continue`.

If a conflict cannot be resolved with confidence (the two sides change the same
behaviour in incompatible ways, or the right answer is a design decision),
`git -C <wt> rebase --abort` and ask Laura. Never push a half-resolved branch.

## Check the result

1. `git -C <wt> range-diff <old head>...HEAD` shows how each commit changed.
   Commits that conflicted should differ only where the base moved underneath
   them.
2. Run the cheapest relevant check for the files that conflicted, such as
   building or testing the affected Go package, or `tofu validate` for the
   affected module, when the repo makes that quick. Skip it when nothing
   conflicted.

## Push

```
git -C <wt> push --force-with-lease origin <branch>
```

Never use `--force`.

## Report

A few lines: the base and how many commits the branch moved over, each commit
that conflicted with a one-line note on how it was resolved, any check run and
its result, and that the push succeeded. Quote the error if it did not.

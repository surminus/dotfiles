---
name: ci
description: >
  Find why CI is failing on a PR, fix it in the commit that introduced the
  problem, squash the fix in and force push, then watch the new run. Use when
  Laura says "/ci", "fix CI", "CI is failing" or "fix CI and repush".
user-invocable: true
---

# CI

Fix the failing checks on a branch and push the fix folded into the commit it
belongs to, with `--force-with-lease`.

## 1. Find the PR

Use the PR or branch Laura names, otherwise the one for the current piece of
work in this session, otherwise `gh pr view` from the current branch. If the
branch is the repo's default branch, stop and say so.

Note `<owner/repo>`, `<n>`, the head branch and the base branch
(`gh pr view <n> --json headRefName,baseRefName`). Find the branch's worktree
with `git -C <repo> worktree list` and run every git command against it with
`git -C <wt>`, and anything else with `env -C <wt>` or the tool's own
directory flag.

## 2. Read the failures

```
gh pr checks <n> -R <owner/repo>
```

- Checks still running and none failed yet: wait with
  `gh pr checks <n> -R <owner/repo> --watch --fail-fast` run in the
  background, then carry on when it finishes.
- Everything passed: say so and stop.

For each failed check, get the log of the failed steps only:

```
gh run view <run id> -R <owner/repo> --log-failed
```

The run id is in the check's link (`gh pr checks <n> --json name,state,link`).
For a check that is not a GitHub Actions run (an external status such as
Scalr or Buildkite), follow its link with the matching tool, or tell Laura
what failed and that the log is not reachable from here.

Find the decisive lines. Do not guess the cause from the check name.

## 3. Decide what kind of failure it is

- **Caused by the branch**: a test, lint, build, plan or policy failure in
  code the branch changes, or a check the branch's change should have
  updated (generated files, lockfiles, changelogs, metadata versions). Fix it.
- **Flaky or infrastructure**: a timeout, runner loss, rate limit, network
  error or a test that fails in code the branch does not touch. Check whether
  the same check fails on the base branch
  (`gh run list -R <owner/repo> --branch <base> --workflow <workflow>`). If it
  is unrelated, re-run only the failed jobs with
  `gh run rerun <run id> -R <owner/repo> --failed` and say why. Do not change
  code to work around it.
- **Fixup commits present**: a check such as `infratool git no-fixups` fails
  only because the branch has unsquashed `fixup!` commits. The squash in
  step 5 fixes it.
- **Not fixable with confidence**: the right fix is a design decision, the
  failure is in someone else's lower stacked PR, or the cause is unclear after
  reading the log and code. Stop and tell Laura what fails and why.

## 4. Fix

Before touching anything:

1. `git -C <wt> status --porcelain`. If anything is uncommitted, stop and ask
   Laura what to do with it. Do not stash or commit it yourself.
2. `git -C <wt> fetch origin <base> <branch>`. If `origin/<branch>` has
   commits not in the local branch (`git -C <wt> log --oneline
   HEAD..origin/<branch>`), stop and show them. Someone else pushed.

Reproduce the failure locally with the same command CI runs, read from the
workflow file under `.github/workflows/`, using the repo's own tooling (in
`ably/infrastructure`, `bin/infratool`). Skip reproduction only when the
command needs credentials or infrastructure that is not available here, and
say so.

Make the fix following the repo's conventions. Find the commit on the branch
that introduced the broken code (`git -C <wt> log -L` or `git blame`) and
commit the fix with `git -C <wt> commit --fixup <sha>`. Fixes for different
commits get separate fixups. Regenerate generated files with the tool that
owns them rather than editing by hand.

Run the reproduced command again and confirm it passes. Run any other cheap
check covering the files touched.

## 5. Squash and push

Keep the existing base, so the squash does not also rebase onto newer
`<base>`:

```
git -C <wt> -c sequence.editor=: rebase -i --autosquash --keep-base origin/<base>
```

If the rebase conflicts, `git -C <wt> rebase --abort` and ask Laura rather
than pushing.

Confirm no subject in `git -C <wt> log --format=%s origin/<base>..HEAD`
starts with `fixup!`, `squash!` or `amend!`. Then:

```
git -C <wt> push --force-with-lease origin <branch>
```

Never use `--force`.

If the failure is fixed only by bringing the branch up to date with
`<base>` (the fix already landed there), use `/rebase` instead of squashing.

## 6. Watch the new run

Run `gh pr checks <n> -R <owner/repo> --watch --fail-fast` in the background
and stop until it finishes.

- All checks pass: report.
- A new failure, or the same one again: go back to step 2 once. If it still
  fails after a second fix, stop and report what is failing, what was tried
  and why it did not work.

## Report

A few lines for Laura: each failed check with its cause in one line, what was
fixed and in which commit (or that it was re-run as flaky, and the evidence),
the branch's new head, and the result of the new CI run. Quote the decisive
error line for anything still failing.

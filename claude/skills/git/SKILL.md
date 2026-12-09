---
name: git
description: >
  How to work with git in Laura's repos. Load before staging or committing,
  writing or rewording a commit message, creating a branch or worktree,
  making a fixup, rewriting history (squash, reorder, drop, reset), force
  pushing, or recovering lost work, and before changing existing code whose
  history has not been read yet. The draft-pr skill loads it for its commit
  step.
user-invocable: false
---

# Git

Commit history is a first-class artefact. It records why each change was made
and by whom, and Laura reads it. Treat it with the same care as production
code.

`CLAUDE.md` takes precedence over this skill. Its "Commits and PRs" section
sets the commit message voice and title format, and they are not repeated
here.

## Running git as an agent

- Run every command as `git -C <wt> ...` with the worktree's absolute path.
  One command per tool call, never chained.
- There is no TTY. `git add -p` exits 0 having staged nothing, and any
  command that opens an editor either hangs or accepts an unedited buffer.
  Never use `-p`, `-i` or `-e` without the non-interactive forms below, and
  always pass messages with `-F <file>` or `-m`.
- Do not use Laura's git aliases. Several are interactive (`a`, `squash`),
  destructive (`nuke`, `undo`, `tidy`, `save`, `co`) or assume `main`
  (`changes`).
- `diff.noprefix` is on, so patches from `git diff` have no `a/` and `b/`
  prefixes. Add `--default-prefix` when the patch will be fed to `git apply`.
- `rebase.autoStash` is on, so a rebase on a dirty tree stashes and reapplies
  without saying much. Run `git -C <wt> status --porcelain` before any rebase
  or reset. If anything is uncommitted, stop and ask Laura.

### Find the base branch

Never assume `main`. `<base>` in this skill means:

1. The PR's base, if the branch has a PR:
   `env -C <wt> gh pr view --json baseRefName --jq .baseRefName`. For a
   stacked PR this is the branch below it.
2. Otherwise the remote's default branch:
   `git -C <wt> symbolic-ref --short refs/remotes/origin/HEAD`. It prints
   `origin/main`, so drop the `origin/` to get `<base>`. If it fails, run `git -C <wt> remote set-head origin -a`
   and try again.

Fetch before comparing: `git -C <wt> fetch origin <base>`. The commits on the
branch are `git -C <wt> log --oneline origin/<base>..HEAD`.

## Read the history before changing code

Before modifying existing code, find out why it looks the way it does.
Changing code without knowing why it was written that way is guessing.

```
git -C <wt> log --oneline -15 -- <path>
git -C <wt> blame -L <start>,<end> -- <file>
git -C <wt> log -L <start>,<end>:<file>
git -C <wt> log -S '<string>' --oneline -- <path>
git -C <wt> show <sha>
```

Read the full message of any commit that explains the lines being changed.
If recent commits by someone else touch the same code, tell Laura before
editing, because the change may collide with work in progress.

## Branches and worktrees

Never commit on the default branch. Code changes happen in a worktree at
`<repo>@<branch>`, as `CLAUDE.md` describes. Always start from the latest
remote default branch, never from a local branch that may be stale. Fetch
first, then branch from `origin/<base>`:

```
git -C <repo> fetch origin <base>
git -C <repo> worktree add --no-track -b <branch> <repo>@<branch> origin/<base>
```

`--no-track` stops the new branch taking `origin/<base>` as its upstream.

Branch names are `name/area/description`, for example
`laura/inf-7491/website-dev-stack` or `laura/bugfix/null-pointer-in-auth`.
One branch per logical piece of work. Unrelated work gets its own branch and
worktree.

## When to commit

Commit only when Laura has asked for a commit, or has invoked a skill that
commits (`draft-pr`, `ci`). Otherwise make the file edits and leave staging
and committing to her. The rest of this skill applies once she has asked.

## Staging

Stage by path, and only what belongs in the commit:

```
git -C <wt> add <path> [<path>...]
git -C <wt> diff --cached
```

Read the staged diff before every commit. Do not use `git add .` or
`git add -A` unless `git status --porcelain` shows that every change belongs
in the same commit.

When one file has changes for two commits, stage hunks with a patch:

1. `git -C <wt> diff --default-prefix -- <file> > <scratchpad>/stage.patch`
2. Edit the patch file. Delete each unwanted hunk whole, from its `@@` line
   to the next `@@`. To split inside a hunk, delete the unwanted `+` lines
   and change the leading `-` of unwanted removals to a space. Then put each
   kept `+` line directly after the `-` line it replaces, so the hunk reads
   top to bottom as the staged file should. A misordered hunk still applies
   and stages the lines in the wrong order.
3. `git -C <wt> apply --cached --recount <scratchpad>/stage.patch`
4. Check `git -C <wt> diff --cached` shows only the intended change, and
   `git -C <wt> diff` still has the remainder.

Undo staging with `git -C <wt> restore --staged <path>`.

## What goes in a commit

One logical change per commit. Renaming a function and fixing a bug are two
commits. A feature that touches three files is one. Each commit builds and
passes on its own where the repo makes that checkable.

When asked to commit a pile of changes, split it into atomic commits instead
of one catch-all.

Before creating a commit, read `git -C <wt> log --oneline origin/<base>..HEAD`
and decide whether the staged change is a new logical change or a correction
to a commit already on the branch. A correction goes in as a fixup (below),
not as a new commit, even when the target is the latest commit. Do not amend
unless Laura asks for it.

## Commit messages

The diff shows what changed. The message says why: the problem, the
motivation, what was wrong before. Follow `CLAUDE.md` for voice and title
format.

- If the reason for a change is not known from the conversation, the ticket
  or the code, ask Laura with AskUserQuestion. Do not write a vague message
  or invent a reason.
- The size of the diff does not set the length of the message. A
  one-character fix for an outage needs the full explanation of what went
  wrong.
- Never write a list of files changed or a restatement of the diff.
- Match the title conventions already in the repo's log
  (`git -C <wt> log --oneline -15`) where they say more than `CLAUDE.md`.

Write the message to a file in the scratchpad, including any `Co-Authored-By`
trailer the session's attribution reminder asks for, then:

```
git -C <wt> commit -F <scratchpad>/msg.txt
```

## Fixups

A correction to an earlier commit on the branch (a typo, a missing import, a
review fix) is a fixup of that commit, so the history keeps one commit per
logical change:

```
git -C <wt> commit --fixup <sha>
```

Find `<sha>` with `git blame` or `git log -L` on the corrected lines.
Corrections to different commits get separate fixups. A fixup needs no
message.

Fixups are squashed before review. Use the `repush` skill, which squashes and
force pushes. To squash without pushing:

```
git -C <wt> -c sequence.editor=: rebase -i --autosquash --keep-base origin/<base>
```

`--keep-base` keeps the squash from also rebasing onto a newer base. Then
verify as described under "Rewriting history".

## Rebasing

Integrate upstream changes with rebase, never merge. Never run `git merge` or
a `git pull` that creates a merge commit. Rebase early and often, because
small conflicts are easier to resolve than one large set.

Use the `rebase` skill to bring a branch up to date. It covers the checks,
conflict resolution and the push. Its conflict steps apply to any rebase
that stops, along with two rules:

- Do not `git rebase --skip` to get past a conflict. Skipping drops the
  commit. Resolve each conflict in the commit being replayed.
- `rerere` is enabled, so a resolution is recorded and replayed if the same
  conflict appears again. Check a replayed resolution still makes sense
  before continuing.

## Rewriting history

Rewrite only the commits on the branch (`origin/<base>..HEAD`). Rewriting a
pushed branch is fine, as long as the check below shows nobody else has
pushed to it. Never rewrite the default branch.

Before any rewrite:

1. `git -C <wt> status --porcelain` is empty.
2. If the branch is pushed, `git -C <wt> fetch origin <branch>`, then
   `git -C <wt> log --oneline HEAD..origin/<branch>` prints nothing. Output
   means someone else has pushed. Stop and show Laura the commits.
3. Record the old head: `git -C <wt> rev-parse HEAD`.

After any rewrite, check the result. A rebase that exits 0 can still have
lost a commit.

- `git -C <wt> log --oneline origin/<base>..HEAD` has the expected commits,
  and none starts with `fixup!`, `squash!` or `amend!`.
- `git -C <wt> diff <old head> HEAD` is empty when only history was meant to
  change (squash, reorder, reword).
- `git -C <wt> range-diff <old head>...HEAD` shows how each commit changed.

### Reword

The latest commit: `git -C <wt> commit --amend -F <scratchpad>/msg.txt`.

An earlier commit: use the todo method below with an
`exec git commit --amend -F <scratchpad>/msg.txt` line directly after its
`pick` line. `git commit --fixup=reword:<sha>` rejects both `-m` and `-F`.

### Reorder, squash or reword through the todo

Do not edit the todo with `sed` one-liners. A wrong expression deletes a
line, the commit is dropped and the rebase still succeeds. Write the whole
todo instead:

1. `git -C <wt> log --reverse --format='pick %h %s' origin/<base>..HEAD > <scratchpad>/todo.txt`
2. Edit the file: reorder lines, change `pick` to `fixup` or `squash`, add
   `exec` lines. Keep every commit unless dropping it is the goal.
3. `GIT_SEQUENCE_EDITOR='cp <scratchpad>/todo.txt' git -C <wt> rebase -i --keep-base origin/<base>`

### Drop a commit

Dropping a commit deletes work, so it needs Laura's confirmation (next
section). Then:

```
git -C <wt> rebase --onto <sha>~1 <sha>
```

Resolve conflicts in later commits as in any rebase.

## Destructive operations

These can lose work: `reset --hard`, dropping commits, `clean`,
`restore`/`checkout --` over uncommitted changes, `stash drop` and
`branch -D`. Force pushing has its own rules below.

1. Get Laura's confirmation with AskUserQuestion first, stating exactly what
   will be discarded. A skill she invoked that includes the operation
   (`repush`, `rebase`, `ci`) counts as confirmation for that operation only.
2. Make a backup ref before acting:
   `git -C <wt> branch backup/<branch>-<short sha> HEAD`. Tell Laura its
   name in the report and leave it in place.
3. Uncommitted changes are in no ref and no reflog, so a backup branch does
   not cover them. Never discard, stash or commit them without asking Laura.

### Force pushing

Force pushing a working branch needs no confirmation. Never force push the
default branch or any other shared long-lived branch. Always
`--force-with-lease`, never `--force`:

```
git -C <wt> push --force-with-lease origin <branch>
```

The lease is the `origin/<branch>` ref from the last fetch. Force push only
after the pushed-branch check under "Before any rewrite" passed, and do not
fetch the branch between that check and the push. A fetch in between
refreshes the lease, and the push then overwrites anything pushed by someone
else in the meantime. If the push is rejected as stale, stop and tell Laura.

### Recreating a branch

Last resort, when a rebase conflicts on nearly every commit because the
branch has diverged too far. It throws away the branch's commit history, so
it is never a shortcut around ordinary conflicts.

1. `git -C <wt> rebase --abort`
2. Ask Laura with AskUserQuestion, saying how many commits will be replaced.
3. `git -C <wt> branch backup/<branch>-<short sha> HEAD`
4. Collapse the branch into one temporary commit on its old base:
   `git -C <wt> merge-base origin/<base> HEAD`, then
   `git -C <wt> reset --soft <merge base>` and
   `git -C <wt> commit -m 'temp: whole branch'`.
5. `git -C <wt> rebase origin/<base>` and resolve the conflicts once.
6. `git -C <wt> reset origin/<base>` leaves the result uncommitted in the
   working tree. Stage and commit it as new atomic commits, reusing the
   original messages from the backup branch where they still fit.

## Before pushing for review

Read the branch in order: `git -C <wt> log --reverse -p origin/<base>..HEAD`
(use `--stat` instead of `-p` for a large branch, then `git show <sha>` where
needed). Check that:

- each commit is one logical change
- each message explains why
- no fixup commits remain
- the order reads as a sequence, with groundwork before the change that
  depends on it

Fix what fails with the methods above before pushing. Pushing and opening
the PR belong to the `draft-pr` skill, marking it ready to
`request-review`, and failing checks to `ci`.

## Recovery

Committed work is recoverable for weeks after a bad rebase or reset.

```
git -C <wt> reflog -20
git -C <wt> reset --hard <sha from the reflog, the recorded old head, or the backup branch>
```

`ORIG_HEAD` is the head before the last rebase or reset. Recovering with
`reset --hard` is itself destructive to whatever is currently checked out, so
the same confirmation and clean-tree checks apply.

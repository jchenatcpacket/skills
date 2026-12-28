---
name: squash-commits
description: Squash all commits on the current branch into a single commit, keeping the first (oldest) commit's message as the message of the squashed commit. Use when the user asks to squash, combine, or collapse a branch's commits into one.
---

# Squash Commits

Squash every commit on the current branch into one commit whose message is the message of the **first (oldest)** commit being squashed. The resulting file contents must be identical to the current `HEAD`.

## Scope

- By default, squash the commits on this branch since it diverged from the base branch (`BASE..HEAD`).
- If the user says to squash the **entire history** (or the repo has no base branch, e.g. a single-branch repo), squash everything from the root commit.
- Never touch staged, unstaged, or untracked work; only committed history is squashed.

## Steps

### 1. Check preconditions

```bash
git rev-parse --abbrev-ref HEAD      # must be a branch, not "HEAD" (detached)
git status --porcelain               # must be empty
```

- If `HEAD` is detached, stop and tell the user.
- If the working tree or index is not clean, stop and tell the user to commit or stash first. Don't stash for them.
- If a rebase, merge, or cherry-pick is in progress (`.git/rebase-merge`, `.git/rebase-apply`, `.git/MERGE_HEAD`, `.git/CHERRY_PICK_HEAD`), stop.

### 2. Find the base

Use the base branch the user names. Otherwise try, in order: the PR base from `gh pr view --json baseRefName -q .baseRefName`, then `origin/HEAD`, `main`, `master`. Skip a candidate that is the current branch itself.

```bash
BASE=$(git merge-base HEAD <base-branch>)
git log --oneline --reverse "$BASE"..HEAD
```

- If there are 0 commits in `BASE..HEAD`, say there's nothing to squash and stop.
- If there is exactly 1 commit, say it's already a single commit and stop.
- If squashing the entire history, set `BASE=""` and list commits with `git log --oneline --reverse HEAD`.

### 3. Pick the message

The first commit is the oldest one in the range:

```bash
if [ -n "$BASE" ]; then
  FIRST=$(git rev-list --reverse "$BASE"..HEAD | head -n1)
else
  FIRST=$(git rev-list --max-parents=0 HEAD | tail -n1)   # root commit
fi
git log -1 --format=%B "$FIRST"
```

Use that message exactly, the full subject and body, unedited.

### 4. Back up, then squash

Create a backup branch so the squash can be undone if anything goes wrong, and record its SHA:

```bash
BRANCH=$(git rev-parse --abbrev-ref HEAD)
BACKUP="backup/$BRANCH-$(date +%Y%m%d-%H%M%S)"
git branch "$BACKUP" HEAD
OLD_TIP=$(git rev-parse --short HEAD)
```

Build one commit with HEAD's tree and the first commit's message, then move the branch to it. This works the same whether or not the range starts at the root, and doesn't touch the index or working tree:

```bash
if [ -n "$BASE" ]; then
  NEW=$(git log -1 --format=%B "$FIRST" | git commit-tree "HEAD^{tree}" -p "$BASE")
else
  NEW=$(git log -1 --format=%B "$FIRST" | git commit-tree "HEAD^{tree}")
fi
git reset --soft "$NEW"
```

The author and committer of the new commit are the current git user, with the current date.

### 5. Verify

```bash
git diff --quiet "$BACKUP" HEAD && echo "tree identical"
git log --oneline -n 3
git log -1 --format=%B HEAD
```

Verification passes only if both hold:

- The diff against the backup is empty.
- `HEAD` has exactly one commit past `BASE` (or is the only commit, for whole-history squashes).

**If verification passes**, delete the backup branch:

```bash
git branch -D "$BACKUP"
```

**If verification fails**, restore with `git reset --hard "$BACKUP"`, **keep the backup branch**, and report what went wrong.

### 6. Don't push

Don't push. If the branch has an upstream (`git rev-parse --abbrev-ref @{u}` succeeds), tell the user the history was rewritten and that publishing it needs `git push --force-with-lease`; push only if they ask.

## Finish

Tell the user:

- how many commits were squashed and onto which base (branch name and short SHA),
- the new commit's short SHA and subject line,
- if verification passed: that the backup branch was deleted, and the old tip's SHA (the backup's SHA) so the user can still undo with `git reset --hard <sha>` while it's in the reflog,
- if verification failed: that the branch was restored, the backup branch name (kept), and what failed,
- whether a force push is needed.

---
name: pr-review
description: Review a PR and create comments. Reviews only the committed changes on the current branch (not staged or unstaged work) and writes a review file listing file, line, severity, and a comment for each potential problem, similar to GitHub Copilot's PR review.
---

# PR Review

Review the pull request on the current branch and write review comments to an output file, in the style of GitHub Copilot's PR review.

## Scope: committed changes only

Review **only** the files and lines changed in commits on this branch.

- **Do not** look at staged changes (`git diff --cached`).
- **Do not** look at unstaged or untracked changes (`git diff`, `git status` working tree entries).
- **Do not** comment on code the PR didn't touch, except where an unchanged line is needed to explain a problem in a changed line.

### Determine the diff

1. Find the base branch. Use the one the user names. Otherwise use the PR's base if `gh pr view --json baseRefName` works, else fall back to `main`, then `master`, then `origin/HEAD`.
2. Compute the merge base and the committed diff:
   ```bash
   BASE=$(git merge-base HEAD <base-branch>)
   git diff --name-status "$BASE" HEAD        # files changed in commits
   git diff -U5 "$BASE" HEAD                  # committed changes with context
   git log --oneline "$BASE"..HEAD            # commits in the PR
   ```
3. Read changed files at the committed version with `git show HEAD:<path>`, not from the working tree, because the working tree may hold uncommitted edits.

If the branch has no commits past the base, say so and stop. Don't fall back to reviewing working-tree changes.

## What to look for

For each changed hunk, check for:

- **Correctness:** logic errors, off-by-one, wrong conditions, null/undefined handling, unhandled errors, race conditions, resource leaks, broken edge cases.
- **Security:** injection, unsafe input handling, hardcoded secrets or credentials, auth/permission gaps, unsafe deserialization, path traversal.
- **Performance:** needless work in loops, N+1 queries, unbounded memory growth, blocking calls in hot or async paths.
- **API and contract changes:** breaking changes to signatures, return types, config, or schemas that callers depend on.
- **Maintainability:** dead code, duplication, misleading names, missing or wrong comments, leftover debug code.
- **Tests:** changed behavior with no test, or tests that don't actually assert the new behavior.

Only report real, specific problems you can point to on a line. Skip style nitpicks a linter or formatter would handle, unless they hide a bug. Don't pad the review; zero findings is an acceptable result.

## Severity

Give every finding one of these levels:

| Severity | Meaning |
|---|---|
| `critical` | Will cause a crash, data loss, security hole, or broken build. Must fix before merging. |
| `high` | Likely bug or wrong behavior in a realistic case. Should fix before merging. |
| `medium` | Edge-case bug, performance problem, or risky pattern. Worth fixing. |
| `low` | Minor maintainability or clarity issue. Optional. |
| `info` | A suggestion or question, not a defect. |

## Line numbers

- Use line numbers in the **new (HEAD) version** of the file, taken from the `+` side of the diff hunk headers (`@@ -a,b +c,d @@`).
- Only anchor a comment to a line that was added or modified in the PR. For a deleted line, anchor to the nearest surviving line and say the issue is about removed code.
- Use a range (`42-48`) when the problem spans several lines.

## Output file

Write the review to `pr-review.md` in the repository root, unless the user names another path. Overwrite it if it exists. Use this format:

````markdown
# PR Review

- **Branch:** `<current-branch>`
- **Base:** `<base-branch>` (`<short merge-base sha>`)
- **Commits reviewed:** <n>
- **Files reviewed:** <n>
- **Findings:** <n> (critical: <n>, high: <n>, medium: <n>, low: <n>, info: <n>)

## Summary

<2–4 sentences: what the PR does, and the most important problems found.>

## Findings

| # | Severity | File | Line | Comment |
|---|---|---|---|---|
| 1 | critical | `src/auth.py` | 42 | Token compared with `==`, which is open to timing attacks. |
| 2 | medium | `src/cache.ts` | 88-95 | ... |

### 1. `src/auth.py:42` — critical

**Problem:** <what is wrong and why it matters, concretely: what input or state triggers it and what happens>

```<language>
<the offending lines from the diff>
```

**Suggestion:** <how to fix it>

```suggestion
<replacement code, when a concrete fix is clear>
```

### 2. ...

## Files reviewed

- `src/auth.py` (modified)
- `src/cache.ts` (added)
````

Rules for the file:

- Sort findings by severity, most severe first, then by file path and line.
- Each finding gets a row in the table **and** a detailed section with the same number.
- Include a ` ```suggestion ` block only when you're confident in the exact replacement.
- If there are no findings, keep the header, summary, and files list, and write "No issues found." under Findings.

## Finish

After writing the file, tell the user its path, the finding counts by severity, and the top one to three issues in a sentence each.

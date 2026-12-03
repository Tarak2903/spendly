---
description: Commit current changes and push them to GitHub
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git branch:*), Bash(git add:*), Bash(git commit:*), Bash(git push:*)
argument-hint: [optional commit message]
---
Commit my current code changes and push them to GitHub.

Current state:
- Status: !`git status --short`
- Branch: !`git branch --show-current`
- Recent commits (for message style): !`git log --oneline -5`

Steps:

1. Run `git diff HEAD` to review what changed.
2. If there are no changes, say so and stop.
3. Stage the relevant files by name. Never stage secrets (`.env`,
   credentials, `*.db`, `venv/`). If you see any, warn me and skip them.
4. Write a concise commit message in the imperative mood that matches
   the style of the recent commits. If I passed a message as an
   argument, use it instead: $ARGUMENTS
5. Commit. End the message with the attribution line from the
   session's system reminder, if there is one.
6. If on `master`/`main`, ask me before pushing. Otherwise push the
   current branch with `git push -u origin <branch>`.
7. Report the commit hash, the branch, and the push result. If the push
   fails, show the error and don't retry with `--force`.

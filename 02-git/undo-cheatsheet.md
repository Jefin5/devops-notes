# Git Undo Cheatsheet

Choose the command based on where the mistake is. Check `git status` before and after using an undo command.

## 1. Unwanted edit that has not been staged

```bash
git restore filename
```

This restores the file in the working directory to the staged version (or to `HEAD` if there is no staged version). Unstaged edits to that file are discarded.

## 2. File staged by mistake

```bash
git restore --staged filename
```

This removes the file's changes from the staging area. It keeps the edits in the working directory, so I can review or edit them.

## 3. Undo a local commit

Only use reset on commits that have not been pushed, as instructed in this assignment.

```bash
git reset --soft HEAD~1
```
Moves the current branch back one commit and keeps the changes staged.

```bash
git reset HEAD~1
```
The default is `--mixed`. It moves the branch back one commit and keeps the changes in the working directory, but unstages them.

```bash
git reset --hard HEAD~1
```
Moves the branch back one commit and resets the staging area and working directory. This can permanently discard uncommitted changes and is dangerous.

## Quick comparison

| Command | Commit history | Staging area | Working directory |
|---|---|---|---|
| `git restore file` | No change | No change to other staged content | Discards that file's unstaged edits |
| `git restore --staged file` | No change | Unstages the file | Keeps its edits |
| `git reset --soft HEAD~1` | Moves back one commit | Keeps changes staged | Keeps changes |
| `git reset HEAD~1` | Moves back one commit | Unstages changes | Keeps changes |
| `git reset --hard HEAD~1` | Moves back one commit | Resets | Resets; work may be lost |

**Safety note:** Do not use `git reset --hard` unless you are certain you no longer need the affected changes. The assignment specifically says to reset only commits that have not been pushed.

# Git Commands – Reference and Practical Notes

This table covers the commands required by the assignment. The **What I observed** column includes the normal expected behaviour; after completing the practical work, replace or supplement it with what appeared on your computer.

| Command | What it does | Example | What I observed |
|---|---|---|---|
| `git config` | Sets or displays Git configuration such as user name and email. | `git config --global user.name "Your Name"` | Sets the name Git records in new commits. |
| `git init` | Creates a new Git repository in the current folder. | `git init` | Git creates a hidden `.git` directory and starts tracking repository history. |
| `git clone` | Copies an existing remote repository to the computer. | `git clone https://github.com/USERNAME/devops-notes.git` | A project folder is created with its files and Git history. |
| `git status` | Shows the current branch and the state of files. | `git status` | Shows whether files are untracked, modified, staged or whether the working tree is clean. |
| `git add` | Places file changes into the staging area. | `git add git-notes.txt` | The selected change is staged for the next commit. |
| `git commit` | Saves staged changes as a commit in local history. | `git commit -m "Add Git notes"` | A new commit is created with a message. |
| `git log` | Displays commit history with details. | `git log` | Shows commit IDs, author, date and commit messages. |
| `git diff` | Shows unstaged changes compared with the index (staging area). | `git diff` | Shows edits that have not been staged. |
| `git restore` | Restores file contents, commonly discarding unstaged edits. | `git restore git-notes.txt` | Unstaged edits to that file are discarded. |
| `git reset` | Moves the current branch pointer and, depending on the option, changes the staging area and working files. | `git reset --soft HEAD~1` | The effect depends on `--soft`, `--mixed` or `--hard`. Use carefully. |
| `git remote -v` | Lists configured remotes and their fetch/push URLs. | `git remote -v` | Shows the remote name (often `origin`) and its URLs. |
| `git push` | Sends local commits to a remote repository. | `git push origin main` | Publishes local commits to the selected remote branch if the push is accepted. |

## Other useful commands used in the assignment

| Command | Purpose |
|---|---|
| `git log --oneline` | Shows a compact, one-line summary for each commit. |
| `git diff HEAD` | Shows differences between the working tree and the latest commit, including staged and unstaged changes. |
| `git diff --staged` | Shows changes staged for the next commit compared with the latest commit. |
| `git restore --staged README.md` | Removes the file from staging without discarding its working-directory edits. |
| `git reset HEAD~1` | Performs a mixed reset by default: moves the branch back one commit and leaves the changes unstaged in the working directory. |
| `git reset --hard HEAD~1` | Moves the branch back one commit and resets both staging and working files. Uncommitted work can be lost. |

## Understanding the diff commands

- `git diff`: compares the working directory with the staging area. It shows changes that are not staged.
- `git diff --staged`: compares the staging area with `HEAD`. It shows changes ready to be committed.
- `git diff HEAD`: compares the working directory (including staged and unstaged changes) with the latest commit.

## Practical observation log

Fill this section using the actual output from your terminal.

| Task | My observation |
|---|---|
| `git status` after cloning | [Write what your terminal displayed.] |
| `git log --oneline` after the first commit | [Write the commit summary you saw.] |
| `git remote -v` | [Write the remote name and URLs shown.] |
| `git diff` before staging | [Describe the unstaged lines.] |
| `git diff --staged` after staging | [Describe the staged lines.] |
| `git diff HEAD` with staged and unstaged edits | [Describe the combined difference.] |
| After soft reset | [Record the status and where the changes appeared.] |
| After mixed reset | [Record the status and where the changes appeared.] |
| After hard reset | [Confirm whether the last line remained.] |

> Run `git status` frequently. Do not copy example observations as if they were your own terminal results.

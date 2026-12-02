# Git and GitHub – Assignment Questions

## 1. What is the difference between Git and GitHub?

Git is a version-control system that tracks changes in files and saves them as commits. GitHub is an online platform that hosts Git repositories and provides collaboration features. Git can work without GitHub, while GitHub uses Git to manage repository history.

## 2. What is a remote repository, and why do we need one?

A remote repository is a copy of a Git repository hosted on another system, such as GitHub. It lets us share our work, collaborate with others and keep a copy of commits away from our local computer. We use commands such as `git push` and `git pull` to exchange commits with it.

## 3. What is the difference between `git clone` and `git init`?

`git clone` copies an existing repository, including its files and history, from a remote location to the local computer. `git init` creates a new, empty Git repository in the current directory. Clone is used when a repository already exists; init is used to start tracking a new project.

## 4. What is the difference between `git commit` and `git push`?

`git commit` saves staged changes in the local repository's history. `git push` uploads local commits to a remote repository such as GitHub. A commit does not automatically appear on GitHub; it must be pushed.

## 5. What is the difference between `git diff`, `git diff --staged` and `git diff HEAD`?

- `git diff` shows changes in the working directory that have not been staged, compared with the staging area.
- `git diff --staged` shows changes in the staging area compared with the latest commit (`HEAD`).
- `git diff HEAD` shows all differences between the working directory and the latest commit, including staged and unstaged changes.

## 6. What is the difference between `git restore <file>` and `git restore --staged <file>`?

`git restore <file>` discards unstaged changes in the working directory for that file by restoring its contents from the staging area (or `HEAD` when there is no staged version). `git restore --staged <file>` removes the file's changes from the staging area but keeps the edits in the working directory.

## 7. What is the difference between `git reset --soft`, `--mixed` and `--hard`? Which one is dangerous, and why?

All three reset modes can move the current branch back to an earlier commit, but they treat the changes differently:

- `--soft`: keeps the changes staged.
- `--mixed` (the default): keeps the changes in the working directory but unstages them.
- `--hard`: resets the staging area and working directory as well as moving the branch.

`--hard` is the most dangerous because it can discard changes from the working directory and staging area. I should use it only when I am certain I do not need those changes. The assignment also says to reset only commits that have not been pushed.

## 8. Why should you commit often and write clear commit messages?

Small, frequent commits make it easier to understand the history and identify which change caused a problem. Clear commit messages explain the purpose of each change, making the project easier to review, maintain and collaborate on.

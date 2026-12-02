# The Three Areas of Git

Git work commonly moves through three areas:

| Area | Meaning | Example |
|---|---|---|
| Working directory | The checked-out project files where I create or edit content. | Editing `git-notes.txt`. |
| Staging area (index) | The selected changes prepared for the next commit. | Running `git add git-notes.txt`. |
| Repository (local history) | The committed snapshots stored in Git history. | Running `git commit -m "Update git notes"`. |

## Simple workflow

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Git Repository
       |
       | git push
       v
Remote Repository (GitHub)
```

## In my own words

I first make changes in the working directory. I use `git add` to choose which changes should be included in the next commit. Then `git commit` saves those staged changes in my local repository history. Finally, `git push` sends commits to the remote repository on GitHub.

A change is not committed just because I edited a file, and a local commit is not automatically uploaded to GitHub.

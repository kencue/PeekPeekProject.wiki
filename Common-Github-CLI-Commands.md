| Command | Purpose |
| --- | --- |
| `git pull` | When you want to update your local machine repository. |
| `git status` | When you want to check the what files have been added, deleted, modified, staged/unstaged for a commit, or stashed. |
| `git add -a` | Stage all file changes, so you can commit them later |
| `git add <path/to/file>` | Stage specific file/s |
| `git commit -m "commit message"` | When you want to commit the staged changes to your local machine repository. |
| `git commit -a -m "commit message"` | Stages all files AND commits to local repo |
| `git push` | Pushes all commits from local repo to origin repo |

## Notes:
- Staging files means the modified/added/deleted files are grouped together so they can be committed to the repository.
- Local repository is the copy of the repo in your machine.
- Origin repository is the repo in the github site. This is different from your local repository. You push/pull to the origin in order to sync with it.
- `origin/master` refers to the Origin repository `master` branch.

## References:
- [Github Git Cheatsheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)

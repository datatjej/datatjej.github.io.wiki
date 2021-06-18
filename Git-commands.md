## Fix mistakes
- `git reset --hard`: revert index and files to a previous commit
- `git reset --soft HEAD~1`: revert back to previous commit while preserving changes in files

## Manage branches
- `git checkout -b <name_of_branch>` - create new branch with a specific name
- `git branch -d <name_of_branch>` - delete branch locally
- `git push origin --delete <name_of_branch>` - delete branch remotely

## List branches
- `git branch` - see all local git branches
- `git branch -r` - see all remote branches
- `git branch -a` - see all local and remote branches
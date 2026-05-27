## Aliases
- `git config --global alias.<alias> "<command without git prefix>"` <br> (e.g. `git config --global alias.co "checkout"`)

## Compare branches
- `git diff <other_branch> -- <file_path>`: compare a file in your currently checked out branch to another branch's version of that file

## Fix mistakes
- `git reset --hard`: revert index and files to a previous commit
- `git reset --soft HEAD~1`: revert back to previous commit while preserving changes in files
- `git rm --cached <file-name>`: remove files remotely but keep them locally (add, commit and push afterwards)

## Manage branches
- `git checkout -b <branch-name>` - create new branch with a specific name
- `git push origin <branch-name>` - create branch remotely and push to it 
- `git branch -d <branch-name>` - delete branch locally
- `git push origin -d <branch-name>` - delete branch remotely

## Rebase 
- `git pull --rebase=i origin main` - fetch origin/main and rebase your currently checked out feature branch onto the remote main branch.<br> 
<br> OR:
1) `git fetch origin main`
2) `git rebase origin/main`

## Track remote branch
- Create and checkout a local branch tracking a remote branch: `git checkout --track origin/<remote_branch>`

## List branches
- `git branch` - see all local git branches
- `git branch -r` - see all remote branches
- `git branch -a` - see all local and remote branches

## Tags
- `git checkout tags/<tag> -b <branch>` - checkout a Git tag

## Credentials
- `git config --list` - list user name, email address etc. 

## Line endings
- `git config --list` - view current Git settings.
- `git config --global core.autocrlf input` - use original line endings ([more info](https://stackoverflow.com/questions/3206843/how-line-ending-conversions-work-with-git-core-autocrlf-between-different-operat)).

## Remove merged feature branches (locally)
- `git branch --merged | grep -Ev "(^\*|master|main|other-branch-to-skip)" | xargs git branch -d`

## Sortcuts
1. Create `~/.bash_aliases`
2. Add some aliases: 
``` bash
alias gl='git log'
alias gco= 'git checkout'
alias gcm='git commit -m'
```
3. Restart your terminal.

## Show git branches in WSL
1. `vi .bashrc`
2. paste the following in the appropriate place (commenting out parts of the existing config):
```
parse_git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/[\1]/'
}

if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w \[\e[0;31m\]$(parse_git_branch)\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
fi

#if [ "$color_prompt" = yes ]; then
#    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
#else
#    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
#fi
unset color_prompt force_color_prompt
```
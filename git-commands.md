# Git を使う時に押さえておきたい命令

## Level.0
- git config --global core.editor xxxxxx
- git config --global user.name "xxx xxx"
- git config --global user.email "xxxx@xxxxx.xx.xx"
- git config --global color.ui auto

## Level.1
- git init
- git add
- git status
- git diff
- git commit
- git commit -a
- git log
- git tag -a XXXXX -m XXXXXX
- git tag
- git show XXXXXXXXXXXXXXXXXXX:XXXXX

## Level.2
- git checkout HEAD xxxxx
- git checkout HEAD -- xxxxx
- git checkout -b
- git branch -l
- git checkout xxxx
- git merge xxxx
- git rebase -i HEAD~3  -> git --amend  -> git rebase --continue
- git reflog

## Level.3
- git stash save "xxx xxx xxx xxx"
- git stash list
- git stash pop
- git stash apply stash@{xx}
- git stash drop stash@{xx}

## Level.4
- git log --graph --decorate --pretty=oneline --abbrev-commit
- git clone
- git push xxxx xxxx
- git pull
- git remote add xxx http://xxx.xxx.xxx/xxxxxx.git/
- git remote -v

## Level.5
- git cherry-pick xxxxxxxxxxxxxx
- git checkout --theirs xxxx
- git checkout --ours xxxx
- git show HEAD:xxxxx
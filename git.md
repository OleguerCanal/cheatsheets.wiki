Basic
> git clone --recursive repo

> git status

> git commit -m "Commit_msg"

> git push origin branch

> git checkout branch_name

Git display diffs:
> git diff

Git display tree:
> git log --graph --pretty=oneline --abbrev-commit

Git discard changes and return to previous commit:
> git reset HEAD --hard

IF git HEAD detached: create new branch and merge it
> git checkout -b new_branch

Add submodule:
> git submodule add repo

Update submodules:
> git submodule update

### stash
Git stash changes: (Temporally save a copy of the state and go back to previous commit)
> git stash save "Stash msg"

Git recover stashed data:
Get list
> git stash list

Get custom
> git stash apply stash@{<id_to_recover>}

Get last
> git stash pop

Eliminate stashed items:
> git stash drop stash@{<id_to_recover>}

https://www.bolehvpn.net/shadowsocks-setup-guide-linux/
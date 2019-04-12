## Basic
> git clone --recursive repo

> git status

> git commit -m "Commit_msg"

> git push origin branch

> git checkout branch_name

Git merge accepting incoming changes

> git merge --strategy-option theirs

Git display diffs:
> git diff

Git display tree:
> git log --graph --pretty=oneline --abbrev-commit

Discard last commit:
> git reset --hard HEAD^

IF git HEAD detached: create new branch and merge it
> git checkout -b new_branch

Add submodule:
> git submodule add repo

Update submodules:
> git submodule update

## Adding ssh keys
0. If you don't have a ssh service installed [link](https://github.com/OleguerCanal/cheatsheets/wiki/SSH-in-Linux)

1. Generate key:

`ssh-keygen -t rsa -b 4096 -C "oleguer.canal@hotmail.com"`

2. Enter a path like this one:

`/home/xyz/.ssh/github`

3. Enter unique passphrase for security

4. Start ssh-agent at the background

`eval "$(ssh-agent -s)"`

5. Add new key to ssh agent:

`ssh-add ~/home/xyz/.ssh/github`

6. Copy key

`sudo apt-get install xclip`

`xclip -sel clip < ~/.ssh/github.pub`

7. Go to github -> profile -> Settings -> SSH and GPG keys -> New SSH Key: paste key

8. Check that everything is ok:
`ssh -T git@github.com`

9. If after typing `yes` you see something like `Hi username! You've successfully authenticated, bla bla` you are good to go

## stash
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
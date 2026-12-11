My generic configuration files
------------------------------

When starting to work on a new machine, I do this in my home directory:
```
cd ~
git init -b master
git remote add origin git@github.com:langner/dotfiles.git
git fetch
git reset origin/master
git branch --set-upstream-to=origin/master master
git status
```

To keep `git status` clean without maintaining ignore rules for every local file or directory in `~`, hide untracked files (you can still list them on demand with `git status -u`):
```
git config --local status.showUntrackedFiles no
```

After resolving any conflicts and possibly adding and pushing new files, I usually exclude `README` and `LICENSE` (and any other unwanted files) from the working tree using sparse checkout:
```
git sparse-checkout set --no-cone '/*' '!/README*' '!/LICENSE'
```

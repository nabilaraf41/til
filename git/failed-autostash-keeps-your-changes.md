# A failed autostash doesn't lose your changes

`git pull --rebase --autostash` with local edits: git stashes them, pulls, then pops the stash back.
If the pop conflicts, you get `UU` files in `git status`, but no merge in progress (`MERGE_HEAD` doesn't exist), which is confusing.

The good part: when the pop fails, git **keeps the stash**. Check:

```
git stash list        # stash@{0}: autostash
```

So it's safe to take the pulled version of the conflicting files:

```
git checkout HEAD -- path/to/file
```

and your old edits are still there in `stash@{0}` if you need them later (`git stash show -p stash@{0}`).

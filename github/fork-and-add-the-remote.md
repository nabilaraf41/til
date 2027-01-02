# `gh repo fork` won't add a remote if you name the repo

I had cloned someone's repo, made a fix, and wanted a fork to push it to. From inside the clone I ran:

```
gh repo fork owner/repo --remote --remote-name fork
```

It didn't fork anything:

```
the `--remote` flag is unsupported when a repository argument is provided
```

The error is the first line, and the full help text comes after it. I was only looking at the last line of the output, so I missed it and then wondered why `git push fork` said there's no such repository.

Inside the clone, leave the name out and it works on the current repo:

```
gh repo fork --remote --remote-name fork
```

Or fork by name, then add the remote yourself:

```
gh repo fork owner/repo --clone=false
git remote add fork https://github.com/YOU/repo.git
```

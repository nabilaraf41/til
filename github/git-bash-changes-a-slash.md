# Git Bash turns `/take` into a Windows path

A project's bot assigns you an issue when you comment `/take`. I did it from Git Bash on Windows:

```
gh issue comment 41 -b "/take"
```

The comment that showed up on GitHub was `C:/Program Files/Git/take`. The bot ignored it, and it looked pretty silly.

Git Bash changes anything that looks like a Unix path before it gives it to a Windows program. Quotes don't stop it.

Send the text through a pipe instead, since only arguments get changed:

```
printf '/take' | gh issue comment 41 -F -
```

Or turn it off for one command:

```
MSYS_NO_PATHCONV=1 gh issue comment 41 -b "/take"
```

# List every file in a GitHub repo without cloning it

I needed to know which repos contain a `SKILL.md`. Cloning 30+ repos for that is silly. One API call per repo does it:

```
gh api "repos/OWNER/REPO/git/trees/main?recursive=1" --jq '.tree[].path | select(endswith("SKILL.md"))'
```

Two catches:

- use the repo's real default branch, it isn't always `main`
- on huge repos the answer has `"truncated": true`, so the list is not complete

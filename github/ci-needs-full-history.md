# CI checkouts only have one commit

`actions/checkout` fetches just the latest commit by default (`fetch-depth: 1`). Any tool that reads git history, like a secret scanner with `--history`, sees almost nothing in CI and happily says "ok".

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

`0` means the full history of every branch and tag. Slower on huge repos, but otherwise the check is just theatre.

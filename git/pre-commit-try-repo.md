# Test a pre-commit hook before you publish it

`pre-commit try-repo` runs a hook straight from a local repo, so you don't need to push and tag first:

```
cd some-test-project
pre-commit try-repo ../my-hook-repo my-hook-id --all-files
```

Two things tripped me up:

- It only sees files git tracks. My new `.pre-commit-hooks.yaml` was "not a file" until I committed it.
- On Windows, the test project and the hook repo must be on the same drive. A temp folder on `C:` with the repo on `E:` failed with "path is on mount 'E:', start on mount 'C:'".

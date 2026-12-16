# A plain `in` check before a regex

My secret scanner took 2 minutes on one repo. Running `git log -p` took 35 seconds. The other 1.5 minutes went to regexes on a handful of lines, one of them 2.2 million characters (a big JSON file in an old commit).

Every rule needs some fixed text: `AKIA`, `ghp_`, `AIza`... So check that first:

```python
HINTS = ("AKIA", "ghp_", "AIza", "sk-")
if not any(h in line for h in HINTS):
    continue
```

`in` on a string runs in C and gives up fast. That cut the scan to about 30 seconds. Joining all the rules into one big `a|b|c` regex didn't help at all.

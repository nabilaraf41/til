# A script that gets killed can lose its output

I ran a slow script with a time limit. It hit the limit, and I got nothing at all, not even the first line it printed:

```python
import time
print("found 3 files")
time.sleep(30)
```

```
$ timeout 3 python slow.py | cat
$ timeout 3 python -u slow.py | cat
found 3 files
```

In a terminal, Python writes each line right away. When the output goes to a pipe or a file, it saves the text up and writes it in bigger pieces. If the script is killed before that, the text is gone. It looks like the script never started.

`python -u` turns the saving up off. For a single line, `print(..., flush=True)` does the same. For a tool you can't change the command of, set `PYTHONUNBUFFERED=1`.

Useful for anything with a time limit: CI jobs, cron, background tasks.

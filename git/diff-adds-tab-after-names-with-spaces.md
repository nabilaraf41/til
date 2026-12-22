# git diff puts a tab after file names with spaces

In `git log -p`, the line for a file called `my file.py` is `+++ b/my file.py<TAB>`. The tab marks where the name ends. Parse the line yourself and you get a name with an invisible tab in it:

```python
path = line[6:].rstrip("\t")
```

Names without spaces have no tab, so a test with `a.py` never shows it.

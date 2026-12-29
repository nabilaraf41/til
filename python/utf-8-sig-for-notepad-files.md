# Read files people edit on Windows with `utf-8-sig`

Notepad can save a text file as "UTF-8 with BOM". That puts an invisible character, `\ufeff`, at the very start.
Plain `utf-8` keeps it:

```python
Path("RULES.md").read_text(encoding="utf-8")      # '\ufeff# Rules\n'
Path("RULES.md").read_text(encoding="utf-8-sig")  # '# Rules\n'
```

It looks the same when you print it, but `text.startswith("#")` is False, and if you copy the text into the middle of another file the hidden character goes with it.

`utf-8-sig` also reads files without a BOM, so it's safe to use for reading everywhere. Don't write with it, or you add the BOM yourself.

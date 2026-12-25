# Put the optional spaces inside the "not followed by"

I wanted to find calls like `eval(text)`, but not TypeScript declarations like `eval(script: string)`:

```python
re.search(r"eval\(\s*(?!\w+:)", "eval(  script: string")   # matches, wrong
```

`\s*` can give spaces back. When the check fails after two spaces, the regex tries again with one space.
Now the next character is a space, not a word, so "not followed by a word and `:`" is true.

Move the spaces inside:

```python
re.search(r"eval\((?!\s*\w+:)", "eval(  script: string")   # no match
```

The same goes for anything that can be shorter (`*`, `+`, `?`) right before `(?!...)`.

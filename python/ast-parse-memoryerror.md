# ast.parse can raise MemoryError on a tiny file

I had a tool that reads other people's Python files and skips the ones that don't parse:

```python
try:
    tree = ast.parse(text)
except SyntaxError:
    continue
```

One 20 KB file still crashed it:

```python
ast.parse("-" * 20000 + "1")
# MemoryError: Parser stack overflowed - Python source too complex to parse
```

The PC wasn't out of memory. The parser has a limit on how deep code can be nested, and this is the error it uses for it (seen on Python 3.13). Too many brackets gives a normal `SyntaxError`, so testing with `((((` didn't show the problem.

If the files aren't yours, catch these too:

```python
except (SyntaxError, ValueError, MemoryError, RecursionError):
```

Generated code is where you'd meet this, not code people write by hand.

# `$` lets a newline through in Python

I checked a file name with `^[a-z]+$` and thought it was strict. It isn't:

```python
re.match(r"^[a-z]+$", "a\n")    # matches!
re.fullmatch(r"[a-z]+", "a\n")  # None
```

In Python, `$` also matches just before a newline at the end. For checking input, use `re.fullmatch`.

JavaScript is different: `/^[a-z]+$/.test("a\n")` is `false`, unless you add the `m` flag. So the same pattern can be safe in one language and not in the other.

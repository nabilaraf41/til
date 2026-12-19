# A date regex checks the shape, not the date

`^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$` looks strict, but `2026-02-31` matches it. Regex knows digits, not calendars.

Let a parser do the real check:

```python
import datetime
datetime.date.fromisoformat("2026-02-31")  # ValueError: day is out of range for month
```

Use the regex to reject junk fast, then parse. The same goes for emails, URLs and HTML.

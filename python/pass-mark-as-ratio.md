# Write a pass mark as a ratio, not a number

`if score >= 45` works for a 50-question test and silently fails every shorter one: 10 out of 10 is "not yet".

Compare a ratio instead, and keep it in integers so there are no float surprises:

```python
passed = 10 * score >= 9 * total   # 90%: 45/50, 9/10, 1/1 all pass; 44/50 fails
```

Found this in my own chat-teleport self-test.

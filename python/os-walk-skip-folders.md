# Make os.walk skip a folder

I was scanning a project and got results from inside the virtualenv. Filtering the paths afterwards works, but Python still walks through every file in there.

Change `dirs` in place and `os.walk` never goes in:

```python
for folder, dirs, files in os.walk(root):
    dirs[:] = [d for d in dirs if d != "node_modules" and not Path(folder, d, "pyvenv.cfg").exists()]
```

It has to be `dirs[:] =`. Plain `dirs =` makes a new list and changes nothing.

`pyvenv.cfg` is in every virtualenv, so this catches them whatever the folder is called.

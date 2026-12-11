# Test a package install without a venv

Wanted to check that my `pyproject.toml` really installs, without touching my global Python or making a venv:

```
pip install . --target /tmp/x/lib
PYTHONPATH=/tmp/x/lib python -c "import mymodule"
```

`--target` drops the installed files in one folder. Delete the folder and it's gone. Also a quick way to see what the wheel actually contains.

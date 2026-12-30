# Using gejus

This usage guide shows how to run gejus on text strings, from a one-off entropy count check to a step in a CI job.

```sh
python -m gejus input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |

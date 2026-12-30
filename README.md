# wacip

wacip is a small Python tool for index trace on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

wacip: compact sql utility for index trace (python)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/soneg
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wacip input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and string literals may contain semicolons.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be.

## Example report

```
wacip: statement 1: ok - comments can hide parts of a statement from naive splitters
wacip: statement 2: ok - string literals may contain semicolons
wacip: statement 3: fix - NULL comparisons need IS NULL, not =
wacip: statement 4: warn - identifier quoting differs between dialects (double quotes, 
wacip: statement 5: ok - a trailing semicolon is optional in some clients and require
wacip: statement 6: ok - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

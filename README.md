# qarug

qarug is a small Python tool for idx watch on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

qarug: compact sql utility for idx watch (python)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Why

Two details cause most bugs here. First, comments can hide parts of a statement from naive splitters. Second, string literals may contain semicolons.

## Usage

```sh
python -m qarug input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A trailing semicolon is optional in some clients and required in others.
- Keywords are case-insensitive but identifiers may not be.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.

## Install

```sh
pip install git+https://github.com/tahuq/soneg
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =.

## Example report

```
qarug: statement 1: ok - comments can hide parts of a statement from naive splitters
qarug: statement 2: warn - string literals may contain semicolons
qarug: statement 3: warn - a trailing semicolon is optional in some clients and require
qarug: statement 4: ok - keywords are case-insensitive but identifiers may not be
qarug: statement 5: warn - identifier quoting differs between dialects (double quotes, 
qarug: statement 6: fix - NULL comparisons need IS NULL, not =
qarug: statement 7: warn - comments can hide parts of a statement from naive splitters
qarug: statement 8: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

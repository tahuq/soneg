# zicag

zicag is a small Python tool for title guard on text strings: it reads input, reports what it finds, and exits with a clear status code.

zicag: compact text utility for title guard (python)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Why

The tool exists because whitespace includes more than space and tab in Unicode. A related trap is that case folding is not the same as lowercasing for some scripts.

## Usage

```sh
python -m zicag input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/tahuq/soneg
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
zicag: string 1: fix - whitespace includes more than space and tab in Unicode
zicag: string 2: warn - case folding is not the same as lowercasing for some scripts
zicag: string 3: fix - the longest common subsequence is quadratic in time without 
zicag: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
zicag: string 5: fix - a similarity ratio needs a stated denominator to be comparab
zicag: string 6: ok - grapheme clusters, not code points, are what users see as ch
zicag: string 7: ok - whitespace includes more than space and tab in Unicode
zicag: string 8: fix - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

# suzun

suzun checks HTTP exchanges for csp report problems and prints a short, stable report you can diff in CI.

suzun: compact http utility for csp report (python)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Usage

```sh
python -m suzun input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Vary: Origin is needed when the allowed origin depends on the request. Second, header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/tahuq/soneg
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
suzun: request 1: fix - Vary: Origin is needed when the allowed origin depends on th
suzun: request 2: fix - header names are case-insensitive but some proxies still man
suzun: request 3: warn - a CORS preflight is only sent for non-simple methods or head
suzun: request 4: ok - a 304 response carries no body, so validators matter
suzun: request 5: ok - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

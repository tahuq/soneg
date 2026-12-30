# buwiz

This repository holds buwiz, a dependency-free Python helper that makes mime trace on HTTP exchanges predictable.

buwiz: compact http utility for mime trace (python)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Install

```sh
pip install git+https://github.com/tahuq/soneg
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m buwiz input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that a 304 response carries no body, so validators matter.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

## Example report

```
buwiz: request 1: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
buwiz: request 2: fix - a 304 response carries no body, so validators matter
buwiz: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
buwiz: request 4: fix - header names are case-insensitive but some proxies still man
buwiz: request 5: warn - a CORS preflight is only sent for non-simple methods or head
buwiz: request 6: warn - redirects drop or keep the method depending on the status co
buwiz: request 7: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
buwiz: request 8: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

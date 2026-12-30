# xaxot

xaxot checks JSON documents for utf16 fix problems and prints a short, stable report you can diff in CI.

xaxot: compact json utility for utf16 fix (typescript)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Usage

```sh
npx xaxot input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:tahuq/soneg
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N documents |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A UTF-8 byte order mark before the first brace breaks many strict parsers. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
xaxot: document 1: ok - deeply nested arrays can exhaust a recursive parser's stack
xaxot: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
xaxot: document 3: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
xaxot: document 4: ok - duplicate object keys are legal per RFC 8259 but most parser
xaxot: document 5: fix - a UTF-8 byte order mark before the first brace breaks many s
xaxot: document 6: ok - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

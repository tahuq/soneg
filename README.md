# qakog

This repository holds qakog, a dependency-free TypeScript helper that makes sort count on JSON documents predictable.

qakog: compact json utility for sort count (typescript)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Usage

```sh
npx qakog input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:tahuq/soneg
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- Key order is not significant, so canonical output needs an explicit sort.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
qakog: document 1: ok - NaN and Infinity are not valid JSON even though JavaScript c
qakog: document 2: warn - duplicate object keys are legal per RFC 8259 but most parser
qakog: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
qakog: document 4: warn - key order is not significant, so canonical output needs an e
qakog: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
qakog: document 6: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
qakog: document 7: fix - NaN and Infinity are not valid JSON even though JavaScript c
qakog: document 8: fix - duplicate object keys are legal per RFC 8259 but most parser
qakog: document 9: warn - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

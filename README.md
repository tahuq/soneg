# kigoh

This repository holds kigoh, a dependency-free TypeScript helper that makes chunk report on checksums and digests predictable.

kigoh: compact hash utility for chunk report (typescript)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Usage

```sh
npx kigoh input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:tahuq/soneg
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
kigoh: digest 1: ok - base64 and base64url encodings differ in two characters and 
kigoh: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
kigoh: digest 3: warn - line-ending conversion changes the hash of a text file
kigoh: digest 4: fix - the same file hashed in text mode on Windows can differ
kigoh: digest 5: ok - hex digests may be upper or lower case for the same value
kigoh: digest 6: ok - truncated digests are common in UIs but weaker
kigoh: digest 7: fix - base64 and base64url encodings differ in two characters and 
kigoh: digest 8: ok - SRI strings prefix the algorithm name, which plain digests l
kigoh: digest 9: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

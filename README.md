# tamuv

tamuv grew out of a script I kept copying between projects to handle list trace in Markdown files.

tamuv: compact md utility for list trace (typescript)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Install

```sh
npm install github:tahuq/soneg
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx tamuv input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, fenced code blocks can use backticks or tildes, and the fence length matters.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- HTML blocks inside Markdown switch the parser into a different mode.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
tamuv: file 1: fix - trailing double spaces create hard line breaks that editors 
tamuv: file 2: ok - fenced code blocks can use backticks or tildes, and the fenc
tamuv: file 3: fix - setext headings (underlined with === or ---) are easy to mis
tamuv: file 4: warn - heading anchors differ between renderers when titles contain
tamuv: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
tamuv: file 6: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
tamuv: file 7: fix - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

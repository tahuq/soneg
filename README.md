# wulop

This repository holds wulop, a dependency-free TypeScript helper that makes backoff audit on cron schedules predictable.

wulop: compact cron utility for backoff audit (typescript)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Install

```sh
npm install github:tahuq/soneg
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wulop input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because some implementations accept seconds as a sixth field and others reject it. A related trap is that daylight-saving transitions can skip or repeat a scheduled hour.

## Edge cases it handles

- @reboot and other macros are not portable across schedulers.
- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Time zones must be explicit or the host clock decides.

## Example report

```
wulop: expression 1: warn - some implementations accept seconds as a sixth field and oth
wulop: expression 2: ok - daylight-saving transitions can skip or repeat a scheduled h
wulop: expression 3: warn - @reboot and other macros are not portable across schedulers
wulop: expression 4: fix - quiet hours spanning midnight need wrap-around logic
wulop: expression 5: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
wulop: expression 6: ok - time zones must be explicit or the host clock decides
wulop: expression 7: ok - some implementations accept seconds as a sixth field and oth
wulop: expression 8: fix - daylight-saving transitions can skip or repeat a scheduled h
wulop: expression 9: ok - @reboot and other macros are not portable across schedulers
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

# xeqeq

This repository holds xeqeq, a dependency-free TypeScript helper that makes sched stats on cron schedules predictable.

xeqeq: compact cron utility for sched stats (typescript)


## Links

- [Releases](https://github.com/tahuq/soneg/releases) and [wiki](https://github.com/tahuq/soneg/wiki)

## Install

```sh
npm install github:tahuq/soneg
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xeqeq input.cron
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, time zones must be explicit or the host clock decides. Second, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Some implementations accept seconds as a sixth field and others reject it.

## Example report

```
xeqeq: expression 1: fix - time zones must be explicit or the host clock decides
xeqeq: expression 2: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
xeqeq: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
xeqeq: expression 4: warn - quiet hours spanning midnight need wrap-around logic
xeqeq: expression 5: warn - @reboot and other macros are not portable across schedulers
xeqeq: expression 6: fix - some implementations accept seconds as a sixth field and oth
xeqeq: expression 7: ok - time zones must be explicit or the host clock decides
xeqeq: expression 8: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
xeqeq: expression 9: fix - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

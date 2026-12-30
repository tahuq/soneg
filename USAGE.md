# Using xeqeq

This usage guide shows how to run xeqeq on cron schedules, from a one-off sched stats check to a step in a CI job.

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

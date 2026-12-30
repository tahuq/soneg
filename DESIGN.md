# xeqeq design notes

These design notes explain why xeqeq keeps its sched stats report sorted, small and free of runtime dependencies.

Goals: sched stats for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Some implementations accept seconds as a sixth field and others reject it, so the parser treats that case explicitly.

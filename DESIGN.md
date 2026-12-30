# zicag design notes

These design notes explain why zicag keeps its title guard report sorted, small and free of runtime dependencies.

Goals: title guard for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Grapheme clusters, not code points, are what users see as characters, so the parser treats that case explicitly.

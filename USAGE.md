# Using pupox

This usage guide shows how to run pupox on dates and durations, from a one-off duration parse check to a step in a CI job.

```sh
npx pupox sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

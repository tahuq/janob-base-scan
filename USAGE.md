# Using janob-base-scan

This usage guide shows how to run janob-base-scan on HTML pages, from a one-off base scan check to a step in a CI job.

```sh
npx janob-base-scan sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

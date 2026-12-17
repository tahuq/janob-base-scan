# janob-base-scan

A tiny TypeScript checker: base scan for HTML pages, readable in one sitting.

Base scan checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about base scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/janob-base-scan/releases) and [wiki](https://github.com/tahuq/janob-base-scan/wiki)

## Setup

```sh
npm install github:tahuq/janob-base-scan
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## The problem

What goes wrong in practice: browsers repair broken markup differently than strict parsers; and separately, the lang attribute affects hyphenation and screen reader voice.

## Checks

- A canonical link only helps when it points to a reachable page.
- Inline event handlers block a strict content security policy.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Browsers repair broken markup differently than strict parsers. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present.

## Example run

```
[WARN] janob-base-scan page=1 browsers repair broken markup differently than strict parser
[FIXABLE] janob-base-scan page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] janob-base-scan page=3 a canonical link only helps when it points to a reachable pa
[OK] janob-base-scan page=4 inline event handlers block a strict content security policy
[WARN] janob-base-scan page=5 heading levels are often skipped, which hurts navigation for
[FIXABLE] janob-base-scan page=6 relative links resolve against the base element when one is 
[FIXABLE] janob-base-scan page=7 browsers repair broken markup differently than strict parser
[OK] janob-base-scan page=8 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] janob-base-scan page=9 a canonical link only helps when it points to a reachable pa
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

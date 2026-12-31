# wagib

wagib checks dates and durations for jiffy baseline problems and prints a short, stable report you can diff in CI.

wagib - jiffy baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wagib sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
wagib [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
wagib [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
wagib [pass] timestamp #3: the IANA time zone database changes several times a year
wagib [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
wagib [repair] timestamp #5: adding a month to January 31 has no single right answer
wagib [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
wagib [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
wagib [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
wagib [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

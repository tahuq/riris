# wesus

wesus checks dates and durations for countdown hotspot problems and prints a short, stable report you can diff in CI.

wesus - countdown hotspot for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wesus sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |

## What it catches

- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
wesus [repair] timestamp #1: adding a month to January 31 has no single right answer
wesus [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
wesus [note] timestamp #3: the IANA time zone database changes several times a year
wesus [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
wesus [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
wesus [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
wesus [pass] timestamp #7: adding a month to January 31 has no single right answer
wesus [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
wesus [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

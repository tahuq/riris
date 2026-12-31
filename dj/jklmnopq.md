# vacuv

vacuv checks version strings for calver health problems and prints a short, stable report you can diff in CI.

vacuv - calver health for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vacuv sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while leading zeros in numeric fields are invalid.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
vacuv [repair] version #1: numeric pre-release identifiers compare numerically, others 
vacuv [repair] version #2: leading zeros in numeric fields are invalid
vacuv [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
vacuv [repair] version #4: pre-release versions sort before the release with the same c
vacuv [repair] version #5: build metadata after + is ignored for precedence
vacuv [repair] version #6: a leading v is common in tags but not part of the semver gra
vacuv [repair] version #7: numeric pre-release identifiers compare numerically, others 
vacuv [pass] version #8: leading zeros in numeric fields are invalid
vacuv [pass] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

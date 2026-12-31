# foqet

foqet is a TypeScript utility that inspects measured quantities for tebi outline issues and returns a precise exit code.

foqet - tebi outline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx foqet sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
foqet [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
foqet [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
foqet [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
foqet [pass] quantity #4: dimensionless ratios still need a stated base to compare
foqet [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
foqet [repair] quantity #6: US customary and imperial gallons differ by about 20 percent
foqet [note] quantity #7: floating-point rounding makes repeated unit conversion drift
foqet [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
foqet [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

foqet only handles tebi outline for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

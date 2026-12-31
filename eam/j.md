# pizah

pizah exists because cup review on measured quantities kept going wrong in our scripts.

pizah - cup review for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx pizah sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
pizah [note] quantity #1: floating-point rounding makes repeated unit conversion drift
pizah [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
pizah [repair] quantity #3: dimensionless ratios still need a stated base to compare
pizah [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
pizah [note] quantity #5: the abbreviation m can mean metre or minute depending on con
pizah [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pizah only handles cup review for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

pizah only handles cup review for measured quantities. Anything else is left to other tools.

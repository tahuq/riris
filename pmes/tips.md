# xiloq

I wrote xiloq after the third time cycle sample in YAML documents broke a release; it is one TypeScript file.

xiloq - cycle sample for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xiloq sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: a document can hold several streams separated by ---. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
xiloq [note] document #1: a document can hold several streams separated by ---
xiloq [pass] document #2: anchors and aliases can expand exponentially (the billion la
xiloq [pass] document #3: tabs are not allowed for indentation, only spaces
xiloq [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
xiloq [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xiloq [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xiloq only handles cycle sample for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

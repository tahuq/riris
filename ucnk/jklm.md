# qawer

I wrote qawer after the third time recursion sample in YAML documents broke a release; it is one TypeScript file.

qawer - recursion sample for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qawer sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
qawer [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
qawer [note] document #2: anchors and aliases can expand exponentially (the billion la
qawer [pass] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qawer [note] document #4: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qawer only handles recursion sample for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

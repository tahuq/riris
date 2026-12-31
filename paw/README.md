# desak

desak checks YAML documents for anchorref baseline problems and prints a short, stable report you can diff in CI.

desak - anchorref baseline for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx desak sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.

## Getting it

```sh
npm install github:tahuq/riris
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---.

## Sample output

```
desak [note] document #1: tabs are not allowed for indentation, only spaces
desak [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
desak [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
desak [repair] document #4: the Norway problem: unquoted NO, off and y become booleans u
desak [note] document #5: anchors and aliases can expand exponentially (the billion la
desak [pass] document #6: a document can hold several streams separated by ---
desak [note] document #7: tabs are not allowed for indentation, only spaces
desak [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
desak [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

desak only handles anchorref baseline for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

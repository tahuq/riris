# retiw

retiw checks TOML files for overflow recap problems and prints a short, stable report you can diff in CI.

retiw - overflow recap for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Running it

```sh
python -m retiw sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
retiw [note] table #1: local date-times carry no offset and are easy to misread as 
retiw [note] table #2: dotted keys and table headers can define the same table in c
retiw [note] table #3: inline tables cannot span multiple lines in TOML 1.0
retiw [note] table #4: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

retiw only handles overflow recap for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

retiw only handles overflow recap for TOML files. Anything else is left to other tools.

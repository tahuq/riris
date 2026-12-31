# pigox

pigox checks TOML files for hexcase sweep problems and prints a short, stable report you can diff in CI.

pigox - hexcase sweep for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m pigox sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
pigox [repair] table #1: a table cannot be defined twice, even with the same keys
pigox [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
pigox [note] table #3: dotted keys and table headers can define the same table in c
pigox [repair] table #4: local date-times carry no offset and are easy to misread as 
pigox [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
pigox [repair] table #6: integers are 64-bit, so larger values must be strings
pigox [note] table #7: a table cannot be defined twice, even with the same keys
pigox [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pigox only handles hexcase sweep for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

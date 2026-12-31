# paxex

paxex checks TOML files for valuelen recap problems and prints a short, stable report you can diff in CI.

paxex - valuelen recap for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m paxex sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
paxex [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
paxex [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
paxex [note] table #3: integers are 64-bit, so larger values must be strings
paxex [note] table #4: a table cannot be defined twice, even with the same keys
paxex [note] table #5: dotted keys and table headers can define the same table in c
paxex [pass] table #6: local date-times carry no offset and are easy to misread as 
paxex [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
paxex [note] table #8: inline tables cannot span multiple lines in TOML 1.0
paxex [note] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

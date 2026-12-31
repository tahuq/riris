# kemot

kemot is a Python utility that inspects email addresses and headers for blocklist measure issues and returns a precise exit code.

kemot - blocklist measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: internationalized addresses need SMTPUTF8 support end to end. Also, display names with commas must be quoted.

## Running it

```sh
python -m kemot sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
kemot [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
kemot [note] address #2: display names with commas must be quoted
kemot [pass] address #3: plus addressing (user+tag) is supported by many providers bu
kemot [pass] address #4: a valid syntax says nothing about whether the mailbox exists
kemot [pass] address #5: header lines must be folded under 998 characters
kemot [pass] address #6: the local part is case-sensitive by spec but almost never in
kemot [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
kemot [note] address #8: display names with commas must be quoted
kemot [note] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kemot only handles blocklist measure for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

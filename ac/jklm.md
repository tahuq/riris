# bator

bator is a Python utility that inspects email addresses and headers for tlsrpt review issues and returns a precise exit code.

bator - tlsrpt review for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m bator sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
bator [repair] address #1: a valid syntax says nothing about whether the mailbox exists
bator [repair] address #2: the local part is case-sensitive by spec but almost never in
bator [note] address #3: plus addressing (user+tag) is supported by many providers bu
bator [note] address #4: header lines must be folded under 998 characters
bator [pass] address #5: display names with commas must be quoted
bator [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
bator [repair] address #7: a valid syntax says nothing about whether the mailbox exists
bator [pass] address #8: the local part is case-sensitive by spec but almost never in
bator [repair] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bator only handles tlsrpt review for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

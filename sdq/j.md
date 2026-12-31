# fokev

fokev is a Python utility that inspects TLS certificates for asn1 metrics issues and returns a precise exit code.

fokev - asn1 metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m fokev sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
fokev [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
fokev [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
fokev [repair] certificate #3: public certificate lifetimes are capped and keep getting sho
fokev [pass] certificate #4: intermediate certificates must be sent by the server; client
fokev [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
fokev [repair] certificate #6: PEM bundles can hold certificates in any order, but servers 
fokev [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
fokev [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
fokev [repair] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

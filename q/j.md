# zedil

I wrote zedil after the third time tls13 coverage in TLS certificates broke a release; it is one Python file.

zedil - tls13 coverage for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zedil sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
zedil [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
zedil [pass] certificate #2: intermediate certificates must be sent by the server; client
zedil [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
zedil [pass] certificate #4: public certificate lifetimes are capped and keep getting sho
zedil [pass] certificate #5: wildcards cover exactly one label, not sub-subdomains
zedil [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
zedil [note] certificate #7: PEM bundles can hold certificates in any order, but servers 
zedil [pass] certificate #8: intermediate certificates must be sent by the server; client
zedil [repair] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

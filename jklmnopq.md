# tawuk

tawuk exists because heartbleed verdict on TLS certificates kept going wrong in our scripts.

tawuk - heartbleed verdict for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m tawuk sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
tawuk [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
tawuk [note] certificate #2: intermediate certificates must be sent by the server; client
tawuk [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
tawuk [note] certificate #4: public certificate lifetimes are capped and keep getting sho
tawuk [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
tawuk [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
tawuk [pass] certificate #7: the subject CN is ignored by modern clients when a SAN exten
tawuk [repair] certificate #8: intermediate certificates must be sent by the server; client
tawuk [note] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

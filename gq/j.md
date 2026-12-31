# begiq

I wrote begiq after the third time sslv2 checkup in TLS certificates broke a release; it is one Python file.

begiq - sslv2 checkup for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m begiq sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
begiq [pass] certificate #1: the subject CN is ignored by modern clients when a SAN exten
begiq [repair] certificate #2: clock skew on a client makes a fresh certificate look not-ye
begiq [note] certificate #3: public certificate lifetimes are capped and keep getting sho
begiq [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
begiq [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
begiq [repair] certificate #6: intermediate certificates must be sent by the server; client
begiq [pass] certificate #7: the subject CN is ignored by modern clients when a SAN exten
begiq [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
begiq [note] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

begiq only handles sslv2 checkup for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

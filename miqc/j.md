# xeqej

I wrote xeqej after the third time keystore overview in TLS certificates broke a release; it is one Python file.

xeqej - keystore overview for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: PEM bundles can hold certificates in any order, but servers expect leaf first. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m xeqej sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.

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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
xeqej [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
xeqej [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
xeqej [repair] certificate #3: the subject CN is ignored by modern clients when a SAN exten
xeqej [note] certificate #4: clock skew on a client makes a fresh certificate look not-ye
xeqej [repair] certificate #5: wildcards cover exactly one label, not sub-subdomains
xeqej [pass] certificate #6: intermediate certificates must be sent by the server; client
xeqej [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
xeqej [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xeqej only handles keystore overview for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

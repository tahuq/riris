# nusag

nusag is a Python utility that inspects URLs for wss assay issues and returns a precise exit code.

nusag - wss assay for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

It is easy to assume this is solved. It is not: a path of /a/../b normalizes to /b, which some proxies skip, while internationalized domain names are compared in punycode form.

## Running it

```sh
python -m nusag sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
nusag [repair] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
nusag [repair] URL #2: internationalized domain names are compared in punycode form
nusag [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nusag [pass] URL #4: query parameter order is not significant to most servers but
nusag [note] URL #5: default ports (80, 443) are usually dropped in canonical for
nusag [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nusag only handles wss assay for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

# lezeb

lezeb is a Python utility that inspects URLs for nullbyte grade issues and returns a precise exit code.

lezeb - nullbyte grade for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m lezeb sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
lezeb [pass] URL #1: query parameter order is not significant to most servers but
lezeb [repair] URL #2: internationalized domain names are compared in punycode form
lezeb [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
lezeb [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
lezeb [note] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
lezeb [pass] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
lezeb [repair] URL #7: query parameter order is not significant to most servers but
lezeb [note] URL #8: internationalized domain names are compared in punycode form
lezeb [note] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

lezeb only handles nullbyte grade for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# xiqed

xiqed exists because stop roster on color values kept going wrong in our scripts.

xiqed - stop roster for color values, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m xiqed sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
xiqed [repair] color #1: named CSS colors differ slightly from X11 names with the sam
xiqed [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
xiqed [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
xiqed [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
xiqed [note] color #5: alpha may be written as 0-1 or as a percentage
xiqed [pass] color #6: hex colors come in 3, 4, 6 and 8 digit forms
xiqed [pass] color #7: named CSS colors differ slightly from X11 names with the sam
xiqed [note] color #8: WCAG contrast uses relative luminance, not perceived lightne
xiqed [pass] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xiqed only handles stop roster for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

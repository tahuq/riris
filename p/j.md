# ledev

I wrote ledev after the third time latitude glance in geographic coordinates broke a release; it is one Python file.

ledev - latitude glance for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: WGS84 and web mercator coordinates look alike but are not interchangeable. Also, GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m ledev sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
ledev [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
ledev [pass] point #2: GeoJSON puts longitude before latitude, the reverse of most 
ledev [pass] point #3: ring winding order matters in GeoJSON RFC 7946
ledev [note] point #4: polygons that cross the antimeridian need special handling
ledev [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
ledev [repair] point #6: degrees-minutes-seconds strings use several symbol conventio
ledev [repair] point #7: WGS84 and web mercator coordinates look alike but are not in
ledev [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ledev only handles latitude glance for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

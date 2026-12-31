# norob

norob exists because platform survey on Dockerfiles kept going wrong in our scripts.

norob - platform survey for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m norob sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
norob [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
norob [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
norob [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
norob [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
norob [pass] instruction #5: build arguments declared before FROM are only visible to FRO
norob [repair] instruction #6: a .dockerignore file controls what reaches the build context
norob [note] instruction #7: the latest tag is mutable and breaks reproducible builds
norob [repair] instruction #8: ADD auto-extracts local tar archives while COPY does not
norob [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

norob only handles platform survey for Dockerfiles. Anything else is left to other tools.

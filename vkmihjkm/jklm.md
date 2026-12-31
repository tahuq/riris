# giqit

giqit exists because volume sweep on Dockerfiles kept going wrong in our scripts.

giqit - volume sweep for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m giqit sample.docker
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
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
giqit [pass] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
giqit [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
giqit [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
giqit [note] instruction #4: a .dockerignore file controls what reaches the build context
giqit [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
giqit [note] instruction #6: build arguments declared before FROM are only visible to FRO
giqit [pass] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
giqit [repair] instruction #8: ADD auto-extracts local tar archives while COPY does not
giqit [note] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

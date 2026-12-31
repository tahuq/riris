# tanaz

I wrote tanaz after the third time rootfs inventory in Dockerfiles broke a release; it is one Python file.

tanaz - rootfs inventory for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/riris/releases) and [wiki](https://github.com/tahuq/riris/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/riris
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tanaz sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
tanaz [pass] instruction #1: ADD auto-extracts local tar archives while COPY does not
tanaz [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
tanaz [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
tanaz [repair] instruction #4: build arguments declared before FROM are only visible to FRO
tanaz [note] instruction #5: a .dockerignore file controls what reaches the build context
tanaz [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
tanaz [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
tanaz [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
tanaz [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

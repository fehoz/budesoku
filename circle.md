# cahug

cahug is a Python utility that inspects Dockerfiles for network fix issues and returns a precise exit code.

cahug - network fix for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cahug sample.docker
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
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
cahug [repair] instruction #1: a .dockerignore file controls what reaches the build context
cahug [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
cahug [pass] instruction #3: build arguments declared before FROM are only visible to FRO
cahug [note] instruction #4: the latest tag is mutable and breaks reproducible builds
cahug [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
cahug [pass] instruction #6: ADD auto-extracts local tar archives while COPY does not
cahug [note] instruction #7: a .dockerignore file controls what reaches the build context
cahug [note] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
cahug [pass] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

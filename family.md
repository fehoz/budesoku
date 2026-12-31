# hedet

hedet is a Python utility that inspects Dockerfiles for unhealthy audit issues and returns a precise exit code.

hedet - unhealthy audit for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m hedet sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
hedet [note] instruction #1: build arguments declared before FROM are only visible to FRO
hedet [note] instruction #2: ADD auto-extracts local tar archives while COPY does not
hedet [repair] instruction #3: each RUN line creates a layer, so cleanup in a later line do
hedet [repair] instruction #4: a .dockerignore file controls what reaches the build context
hedet [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
hedet [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
hedet [repair] instruction #7: build arguments declared before FROM are only visible to FRO
hedet [pass] instruction #8: ADD auto-extracts local tar archives while COPY does not
hedet [note] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

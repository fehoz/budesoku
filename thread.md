# qumot

I wrote qumot after the third time nocache lint in Dockerfiles broke a release; it is one Python file.

qumot - nocache lint for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m qumot sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
qumot [pass] instruction #1: build arguments declared before FROM are only visible to FRO
qumot [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
qumot [repair] instruction #3: a .dockerignore file controls what reaches the build context
qumot [note] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
qumot [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
qumot [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
qumot [repair] instruction #7: build arguments declared before FROM are only visible to FRO
qumot [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
qumot [repair] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

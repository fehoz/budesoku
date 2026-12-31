# sahix

sahix is a Python utility that inspects Dockerfiles for shell report issues and returns a precise exit code.

sahix - shell report for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sahix sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
sahix [repair] instruction #1: build arguments declared before FROM are only visible to FRO
sahix [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
sahix [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
sahix [repair] instruction #4: a .dockerignore file controls what reaches the build context
sahix [repair] instruction #5: each RUN line creates a layer, so cleanup in a later line do
sahix [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
sahix [repair] instruction #7: build arguments declared before FROM are only visible to FRO
sahix [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
sahix [note] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

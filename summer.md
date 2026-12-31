# pegox

I wrote pegox after the third time healthy stats in Dockerfiles broke a release; it is one Python file.

pegox - healthy stats for Dockerfiles, in Python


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
python -m pegox sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
pegox [repair] instruction #1: build arguments declared before FROM are only visible to FRO
pegox [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
pegox [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
pegox [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
pegox [pass] instruction #5: a .dockerignore file controls what reaches the build context
pegox [pass] instruction #6: ADD auto-extracts local tar archives while COPY does not
pegox [repair] instruction #7: build arguments declared before FROM are only visible to FRO
pegox [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
pegox [note] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

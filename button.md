# pezob

I wrote pezob after the third time dockerfile trace in Dockerfiles broke a release; it is one Python file.

pezob - dockerfile trace for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pezob sample.docker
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, build arguments declared before FROM are only visible to FROM lines.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
pezob [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
pezob [note] instruction #2: build arguments declared before FROM are only visible to FRO
pezob [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
pezob [pass] instruction #4: a .dockerignore file controls what reaches the build context
pezob [repair] instruction #5: the latest tag is mutable and breaks reproducible builds
pezob [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
pezob [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
pezob [note] instruction #8: build arguments declared before FROM are only visible to FRO
pezob [note] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

# sopic

I wrote sopic after the third time dns score in Dockerfiles broke a release; it is one Python file.

sopic - dns score for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sopic sample.docker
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
sopic [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
sopic [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
sopic [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
sopic [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
sopic [repair] instruction #5: a .dockerignore file controls what reaches the build context
sopic [pass] instruction #6: build arguments declared before FROM are only visible to FRO
sopic [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
sopic [repair] instruction #8: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sopic only handles dns score for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# pigin

I wrote pigin after the third time underscore map in TOML files broke a release; it is one Python file.

pigin - underscore map for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pigin sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
pigin [note] table #1: integers are 64-bit, so larger values must be strings
pigin [note] table #2: inline tables cannot span multiple lines in TOML 1.0
pigin [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
pigin [note] table #4: local date-times carry no offset and are easy to misread as 
pigin [pass] table #5: a table cannot be defined twice, even with the same keys
pigin [pass] table #6: dotted keys and table headers can define the same table in c
pigin [pass] table #7: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

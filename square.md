# duxom

duxom is a Python utility that inspects TOML files for leadzero lint issues and returns a precise exit code.

duxom - leadzero lint for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m duxom sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
duxom [note] table #1: a table cannot be defined twice, even with the same keys
duxom [repair] table #2: local date-times carry no offset and are easy to misread as 
duxom [repair] table #3: dotted keys and table headers can define the same table in c
duxom [repair] table #4: integers are 64-bit, so larger values must be strings
duxom [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
duxom [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

duxom only handles leadzero lint for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

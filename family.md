# wuxot

wuxot is a Python utility that inspects TOML files for keyname diff issues and returns a precise exit code.

wuxot - keyname diff for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wuxot sample.toml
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- A table cannot be defined twice, even with the same keys.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
wuxot [note] table #1: inline tables cannot span multiple lines in TOML 1.0
wuxot [note] table #2: local date-times carry no offset and are easy to misread as 
wuxot [pass] table #3: integers are 64-bit, so larger values must be strings
wuxot [repair] table #4: dotted keys and table headers can define the same table in c
wuxot [note] table #5: a table cannot be defined twice, even with the same keys
wuxot [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
wuxot [note] table #7: inline tables cannot span multiple lines in TOML 1.0
wuxot [note] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

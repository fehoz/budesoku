# pakac

I wrote pakac after the third time underscore sort in TOML files broke a release; it is one Python file.

pakac - underscore sort for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pakac sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Dotted keys and table headers can define the same table in conflicting ways. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys.

## Sample output

```
pakac [pass] table #1: dotted keys and table headers can define the same table in c
pakac [pass] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
pakac [repair] table #3: local date-times carry no offset and are easy to misread as 
pakac [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
pakac [pass] table #5: integers are 64-bit, so larger values must be strings
pakac [repair] table #6: a table cannot be defined twice, even with the same keys
pakac [note] table #7: dotted keys and table headers can define the same table in c
pakac [note] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
pakac [pass] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pakac only handles underscore sort for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

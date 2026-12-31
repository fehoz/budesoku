# qivat

I wrote qivat after the third time hexcase report in TOML files broke a release; it is one Python file.

qivat - hexcase report for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m qivat sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
qivat [repair] table #1: local date-times carry no offset and are easy to misread as 
qivat [note] table #2: inline tables cannot span multiple lines in TOML 1.0
qivat [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
qivat [note] table #4: a table cannot be defined twice, even with the same keys
qivat [pass] table #5: dotted keys and table headers can define the same table in c
qivat [note] table #6: integers are 64-bit, so larger values must be strings
qivat [note] table #7: local date-times carry no offset and are easy to misread as 
qivat [pass] table #8: inline tables cannot span multiple lines in TOML 1.0
qivat [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qivat only handles hexcase report for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

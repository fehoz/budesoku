# gohos

gohos is a Python utility that inspects email addresses and headers for smtp diff issues and returns a precise exit code.

gohos - smtp diff for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gohos sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
gohos [pass] address #1: a valid syntax says nothing about whether the mailbox exists
gohos [note] address #2: display names with commas must be quoted
gohos [note] address #3: plus addressing (user+tag) is supported by many providers bu
gohos [pass] address #4: the local part is case-sensitive by spec but almost never in
gohos [pass] address #5: header lines must be folded under 998 characters
gohos [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

gohos only handles smtp diff for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

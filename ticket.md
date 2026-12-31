# pofoc

pofoc is a Python utility that inspects email addresses and headers for preheader map issues and returns a precise exit code.

pofoc - preheader map for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m pofoc sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
pofoc [note] address #1: plus addressing (user+tag) is supported by many providers bu
pofoc [pass] address #2: header lines must be folded under 998 characters
pofoc [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
pofoc [pass] address #4: a valid syntax says nothing about whether the mailbox exists
pofoc [pass] address #5: display names with commas must be quoted
pofoc [repair] address #6: the local part is case-sensitive by spec but almost never in
pofoc [note] address #7: plus addressing (user+tag) is supported by many providers bu
pofoc [note] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pofoc only handles preheader map for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

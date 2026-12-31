# pexin

pexin is a Python utility that inspects email addresses and headers for helo fix issues and returns a precise exit code.

pexin - helo fix for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pexin sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
pexin [pass] address #1: header lines must be folded under 998 characters
pexin [note] address #2: plus addressing (user+tag) is supported by many providers bu
pexin [pass] address #3: a valid syntax says nothing about whether the mailbox exists
pexin [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
pexin [repair] address #5: display names with commas must be quoted
pexin [repair] address #6: the local part is case-sensitive by spec but almost never in
pexin [repair] address #7: header lines must be folded under 998 characters
pexin [repair] address #8: plus addressing (user+tag) is supported by many providers bu
pexin [repair] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

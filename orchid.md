# jenul

I wrote jenul after the third time alignment fix in email addresses and headers broke a release; it is one Python file.

jenul - alignment fix for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jenul sample.email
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
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
jenul [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
jenul [repair] address #2: a valid syntax says nothing about whether the mailbox exists
jenul [repair] address #3: the local part is case-sensitive by spec but almost never in
jenul [pass] address #4: header lines must be folded under 998 characters
jenul [pass] address #5: display names with commas must be quoted
jenul [repair] address #6: plus addressing (user+tag) is supported by many providers bu
jenul [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
jenul [note] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

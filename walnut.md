# digef

I wrote digef after the third time mailbomb fix in email addresses and headers broke a release; it is one Python file.

digef - mailbomb fix for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m digef sample.email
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
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: the local part is case-sensitive by spec but almost never in practice, while plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
digef [note] address #1: the local part is case-sensitive by spec but almost never in
digef [repair] address #2: plus addressing (user+tag) is supported by many providers bu
digef [pass] address #3: a valid syntax says nothing about whether the mailbox exists
digef [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
digef [note] address #5: display names with commas must be quoted
digef [pass] address #6: header lines must be folded under 998 characters
digef [repair] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

digef only handles mailbomb fix for email addresses and headers. Anything else is left to other tools.

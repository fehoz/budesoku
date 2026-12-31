# qofux

I wrote qofux after the third time replyto lint in email addresses and headers broke a release; it is one Python file.

qofux - replyto lint for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, plus addressing (user+tag) is supported by many providers but not all.

## Running it

```sh
python -m qofux sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
qofux [note] address #1: display names with commas must be quoted
qofux [note] address #2: plus addressing (user+tag) is supported by many providers bu
qofux [note] address #3: internationalized addresses need SMTPUTF8 support end to end
qofux [note] address #4: header lines must be folded under 998 characters
qofux [repair] address #5: the local part is case-sensitive by spec but almost never in
qofux [repair] address #6: a valid syntax says nothing about whether the mailbox exists
qofux [note] address #7: display names with commas must be quoted
qofux [repair] address #8: plus addressing (user+tag) is supported by many providers bu
qofux [pass] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qofux only handles replyto lint for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

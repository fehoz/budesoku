# sehit

sehit is a Python utility that inspects email addresses and headers for sender summary issues and returns a precise exit code.

sehit - sender summary for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, header lines must be folded under 998 characters.

## Running it

```sh
python -m sehit sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
sehit [repair] address #1: plus addressing (user+tag) is supported by many providers bu
sehit [repair] address #2: header lines must be folded under 998 characters
sehit [note] address #3: display names with commas must be quoted
sehit [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
sehit [repair] address #5: a valid syntax says nothing about whether the mailbox exists
sehit [pass] address #6: the local part is case-sensitive by spec but almost never in
sehit [pass] address #7: plus addressing (user+tag) is supported by many providers bu
sehit [repair] address #8: header lines must be folded under 998 characters
sehit [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sehit only handles sender summary for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# fehiq

I wrote fehiq after the third time recur watch in dates and durations broke a release; it is one TypeScript file.

fehiq - recur watch for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx fehiq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
fehiq [note] timestamp #1: the IANA time zone database changes several times a year
fehiq [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
fehiq [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
fehiq [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
fehiq [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
fehiq [repair] timestamp #6: adding a month to January 31 has no single right answer
fehiq [pass] timestamp #7: the IANA time zone database changes several times a year
fehiq [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
fehiq [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

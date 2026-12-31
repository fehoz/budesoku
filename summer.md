# macof

macof is a TypeScript utility that inspects dates and durations for uptime trace issues and returns a precise exit code.

macof - uptime trace for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx macof sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
macof [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
macof [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
macof [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
macof [repair] timestamp #4: the IANA time zone database changes several times a year
macof [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
macof [note] timestamp #6: adding a month to January 31 has no single right answer
macof [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
macof [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

macof only handles uptime trace for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

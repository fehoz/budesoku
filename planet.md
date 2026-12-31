# nimil

nimil is a TypeScript utility that inspects dates and durations for calendar watch issues and returns a precise exit code.

nimil - calendar watch for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx nimil sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
nimil [repair] timestamp #1: the IANA time zone database changes several times a year
nimil [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
nimil [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
nimil [note] timestamp #4: adding a month to January 31 has no single right answer
nimil [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
nimil [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
nimil [pass] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

nimil only handles calendar watch for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

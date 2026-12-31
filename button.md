# hegin

I wrote hegin after the third time mega watch in measured quantities broke a release; it is one TypeScript file.

hegin - mega watch for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Running it

```sh
npx hegin sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
hegin [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
hegin [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
hegin [note] quantity #3: the abbreviation m can mean metre or minute depending on con
hegin [note] quantity #4: floating-point rounding makes repeated unit conversion drift
hegin [pass] quantity #5: dimensionless ratios still need a stated base to compare
hegin [note] quantity #6: US customary and imperial gallons differ by about 20 percent
hegin [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
hegin [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
hegin [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

# rikex

rikex is a TypeScript utility that inspects version strings for xrange count issues and returns a precise exit code.

rikex - xrange count for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rikex sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, pre-release versions sort before the release with the same core version.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
rikex [note] version #1: leading zeros in numeric fields are invalid
rikex [note] version #2: pre-release versions sort before the release with the same c
rikex [note] version #3: numeric pre-release identifiers compare numerically, others 
rikex [note] version #4: build metadata after + is ignored for precedence
rikex [pass] version #5: a leading v is common in tags but not part of the semver gra
rikex [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
rikex [repair] version #7: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

rikex only handles xrange count for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

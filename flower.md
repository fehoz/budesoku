# hivel

I wrote hivel after the third time dev scan in version strings broke a release; it is one TypeScript file.

hivel - dev scan for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hivel sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
hivel [pass] version #1: pre-release versions sort before the release with the same c
hivel [repair] version #2: build metadata after + is ignored for precedence
hivel [pass] version #3: a leading v is common in tags but not part of the semver gra
hivel [note] version #4: leading zeros in numeric fields are invalid
hivel [note] version #5: numeric pre-release identifiers compare numerically, others 
hivel [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
hivel [pass] version #7: pre-release versions sort before the release with the same c
hivel [note] version #8: build metadata after + is ignored for precedence
hivel [note] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

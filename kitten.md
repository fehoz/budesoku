# meber

meber is a TypeScript utility that inspects version strings for comparator audit issues and returns a precise exit code.

meber - comparator audit for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx meber sample.semver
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
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
meber [repair] version #1: pre-release versions sort before the release with the same c
meber [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
meber [note] version #3: leading zeros in numeric fields are invalid
meber [note] version #4: a leading v is common in tags but not part of the semver gra
meber [pass] version #5: build metadata after + is ignored for precedence
meber [pass] version #6: numeric pre-release identifiers compare numerically, others 
meber [repair] version #7: pre-release versions sort before the release with the same c
meber [pass] version #8: caret ranges treat 0.x versions differently from 1.x and abo
meber [repair] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

# sobuq

sobuq is a TypeScript utility that inspects version strings for comparator sort issues and returns a precise exit code.

sobuq - comparator sort for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx sobuq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
sobuq [note] version #1: build metadata after + is ignored for precedence
sobuq [note] version #2: numeric pre-release identifiers compare numerically, others 
sobuq [note] version #3: leading zeros in numeric fields are invalid
sobuq [repair] version #4: pre-release versions sort before the release with the same c
sobuq [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
sobuq [pass] version #6: a leading v is common in tags but not part of the semver gra
sobuq [pass] version #7: build metadata after + is ignored for precedence
sobuq [note] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sobuq only handles comparator sort for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

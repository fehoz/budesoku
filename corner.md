# nuxun

I wrote nuxun after the third time minorbump watch in version strings broke a release; it is one TypeScript file.

nuxun - minorbump watch for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.

## Running it

```sh
npx nuxun sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
nuxun [note] version #1: pre-release versions sort before the release with the same c
nuxun [note] version #2: build metadata after + is ignored for precedence
nuxun [repair] version #3: a leading v is common in tags but not part of the semver gra
nuxun [pass] version #4: numeric pre-release identifiers compare numerically, others 
nuxun [note] version #5: leading zeros in numeric fields are invalid
nuxun [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
nuxun [pass] version #7: pre-release versions sort before the release with the same c
nuxun [pass] version #8: build metadata after + is ignored for precedence
nuxun [note] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nuxun only handles minorbump watch for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

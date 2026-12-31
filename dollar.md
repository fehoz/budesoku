# vapav

vapav is a TypeScript utility that inspects YAML documents for recursion score issues and returns a precise exit code.

vapav - recursion score for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: a document can hold several streams separated by ---. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vapav sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
vapav [pass] document #1: a document can hold several streams separated by ---
vapav [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
vapav [pass] document #3: anchors and aliases can expand exponentially (the billion la
vapav [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
vapav [pass] document #5: tabs are not allowed for indentation, only spaces
vapav [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
vapav [repair] document #7: a document can hold several streams separated by ---
vapav [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
vapav [repair] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

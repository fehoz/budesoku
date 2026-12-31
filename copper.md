# jixah

jixah is a TypeScript utility that inspects YAML documents for aliases guard issues and returns a precise exit code.

jixah - aliases guard for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx jixah sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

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
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---.

## Sample output

```
jixah [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jixah [note] document #2: the Norway problem: unquoted NO, off and y become booleans u
jixah [note] document #3: anchors and aliases can expand exponentially (the billion la
jixah [pass] document #4: tabs are not allowed for indentation, only spaces
jixah [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jixah only handles aliases guard for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

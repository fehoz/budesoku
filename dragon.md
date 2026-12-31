# runub

runub is a TypeScript utility that inspects YAML documents for ambiguity stats issues and returns a precise exit code.

runub - ambiguity stats for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. A document can hold several streams separated by ---. On top of that, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Running it

```sh
npx runub sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
runub [repair] document #1: a document can hold several streams separated by ---
runub [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
runub [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
runub [note] document #4: tabs are not allowed for indentation, only spaces
runub [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
runub [pass] document #6: anchors and aliases can expand exponentially (the billion la
runub [note] document #7: a document can hold several streams separated by ---
runub [note] document #8: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
runub [note] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

runub only handles ambiguity stats for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# fipud

I wrote fipud after the third time coercion trace in YAML documents broke a release; it is one TypeScript file.

fipud - coercion trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fipud sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- A document can hold several streams separated by ---.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
fipud [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fipud [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fipud [pass] document #3: anchors and aliases can expand exponentially (the billion la
fipud [pass] document #4: tabs are not allowed for indentation, only spaces
fipud [pass] document #5: a document can hold several streams separated by ---
fipud [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
fipud [pass] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fipud [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fipud only handles coercion trace for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

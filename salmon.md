# xipoj

xipoj is a TypeScript utility that inspects DNS records for svcb report issues and returns a precise exit code.

xipoj - svcb report for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx xipoj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
xipoj [note] record #1: TXT records longer than 255 bytes are split into several str
xipoj [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
xipoj [repair] record #3: a CNAME cannot coexist with other records at the same name
xipoj [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
xipoj [note] record #5: trailing dots make a name absolute; without one it may be co
xipoj [repair] record #6: wildcard records do not match names that exist with other ty
xipoj [pass] record #7: TXT records longer than 255 bytes are split into several str
xipoj [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
xipoj [pass] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xipoj only handles svcb report for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

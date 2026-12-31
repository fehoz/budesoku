# terej

terej is a TypeScript utility that inspects DNS records for rdata lint issues and returns a precise exit code.

terej - rdata lint for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx terej sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, a CNAME cannot coexist with other records at the same name.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
terej [note] record #1: TXT records longer than 255 bytes are split into several str
terej [note] record #2: a CNAME cannot coexist with other records at the same name
terej [repair] record #3: TTLs are cached by resolvers, so lowering one takes effect o
terej [note] record #4: wildcard records do not match names that exist with other ty
terej [repair] record #5: trailing dots make a name absolute; without one it may be co
terej [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
terej [note] record #7: TXT records longer than 255 bytes are split into several str
terej [repair] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

terej only handles rdata lint for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

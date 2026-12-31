# kiwoh

I wrote kiwoh after the third time algorithm count in DNS records broke a release; it is one TypeScript file.

kiwoh - algorithm count for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kiwoh sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: a CNAME cannot coexist with other records at the same name. Also, TXT records longer than 255 bytes are split into several strings.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
kiwoh [note] record #1: a CNAME cannot coexist with other records at the same name
kiwoh [note] record #2: TXT records longer than 255 bytes are split into several str
kiwoh [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
kiwoh [note] record #4: trailing dots make a name absolute; without one it may be co
kiwoh [note] record #5: SPF allows at most 10 DNS lookups during evaluation
kiwoh [note] record #6: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kiwoh only handles algorithm count for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# botev

I wrote botev after the third time rcode stats in DNS records broke a release; it is one TypeScript file.

botev - rcode stats for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Running it

```sh
npx botev sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- TXT records longer than 255 bytes are split into several strings.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
botev [repair] record #1: trailing dots make a name absolute; without one it may be co
botev [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
botev [repair] record #3: a CNAME cannot coexist with other records at the same name
botev [pass] record #4: wildcard records do not match names that exist with other ty
botev [note] record #5: SPF allows at most 10 DNS lookups during evaluation
botev [repair] record #6: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

botev only handles rcode stats for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

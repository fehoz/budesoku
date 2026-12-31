# juwah

I wrote juwah after the third time csync audit in DNS records broke a release; it is one TypeScript file.

juwah - csync audit for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Running it

```sh
npx juwah sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: trailing dots make a name absolute; without one it may be completed with a search domain, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
juwah [note] record #1: trailing dots make a name absolute; without one it may be co
juwah [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
juwah [pass] record #3: TXT records longer than 255 bytes are split into several str
juwah [repair] record #4: a CNAME cannot coexist with other records at the same name
juwah [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
juwah [pass] record #6: wildcard records do not match names that exist with other ty
juwah [repair] record #7: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

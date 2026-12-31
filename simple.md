# qitev

I wrote qitev after the third time ixfr watch in DNS records broke a release; it is one TypeScript file.

qitev - ixfr watch for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Wildcard records do not match names that exist with other types. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qitev sample.dns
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
qitev [pass] record #1: wildcard records do not match names that exist with other ty
qitev [note] record #2: SPF allows at most 10 DNS lookups during evaluation
qitev [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
qitev [note] record #4: TXT records longer than 255 bytes are split into several str
qitev [repair] record #5: a CNAME cannot coexist with other records at the same name
qitev [repair] record #6: trailing dots make a name absolute; without one it may be co
qitev [pass] record #7: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qitev only handles ixfr watch for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

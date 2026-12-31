# bisub

bisub is a TypeScript utility that inspects DNS records for mxprio guard issues and returns a precise exit code.

bisub - mxprio guard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. On top of that, trailing dots make a name absolute; without one it may be completed with a search domain.

## Running it

```sh
npx bisub sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.

## Getting it

```sh
npm install github:fehoz/budesoku
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
bisub [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
bisub [note] record #2: trailing dots make a name absolute; without one it may be co
bisub [note] record #3: TXT records longer than 255 bytes are split into several str
bisub [repair] record #4: a CNAME cannot coexist with other records at the same name
bisub [note] record #5: wildcard records do not match names that exist with other ty
bisub [note] record #6: SPF allows at most 10 DNS lookups during evaluation
bisub [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
bisub [repair] record #8: trailing dots make a name absolute; without one it may be co
bisub [pass] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bisub only handles mxprio guard for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# kuxig

I wrote kuxig after the third time authority diff in URLs broke a release; it is one Python file.

kuxig - authority diff for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m kuxig sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
kuxig [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kuxig [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
kuxig [note] URL #3: default ports (80, 443) are usually dropped in canonical for
kuxig [repair] URL #4: internationalized domain names are compared in punycode form
kuxig [repair] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
kuxig [repair] URL #6: query parameter order is not significant to most servers but
kuxig [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kuxig [repair] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kuxig only handles authority diff for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

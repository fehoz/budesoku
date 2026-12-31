# zemig

zemig is a Python utility that inspects URLs for referrer guard issues and returns a precise exit code.

zemig - referrer guard for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m zemig sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
zemig [pass] URL #1: percent-encoding is case-insensitive in hex digits but many 
zemig [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
zemig [repair] URL #3: default ports (80, 443) are usually dropped in canonical for
zemig [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zemig [pass] URL #5: query parameter order is not significant to most servers but
zemig [pass] URL #6: internationalized domain names are compared in punycode form
zemig [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
zemig [repair] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
zemig [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zemig only handles referrer guard for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

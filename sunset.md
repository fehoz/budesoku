# hupel

I wrote hupel after the third time dataurl map in URLs broke a release; it is one Python file.

hupel - dataurl map for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hupel sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
hupel [repair] URL #1: query parameter order is not significant to most servers but
hupel [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
hupel [pass] URL #3: internationalized domain names are compared in punycode form
hupel [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
hupel [repair] URL #5: default ports (80, 443) are usually dropped in canonical for
hupel [pass] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hupel [note] URL #7: query parameter order is not significant to most servers but
hupel [repair] URL #8: percent-encoding is case-insensitive in hex digits but many 
hupel [note] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

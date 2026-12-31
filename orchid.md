# tukut

tukut is a Python utility that inspects TLS certificates for tlsv1 watch issues and returns a precise exit code.

tukut - tlsv1 watch for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tukut sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
tukut [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
tukut [pass] certificate #2: public certificate lifetimes are capped and keep getting sho
tukut [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
tukut [repair] certificate #4: PEM bundles can hold certificates in any order, but servers 
tukut [note] certificate #5: intermediate certificates must be sent by the server; client
tukut [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
tukut [pass] certificate #7: the subject CN is ignored by modern clients when a SAN exten
tukut [repair] certificate #8: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

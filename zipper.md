# fokem

I wrote fokem after the third time dhe stats in TLS certificates broke a release; it is one Python file.

fokem - dhe stats for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fokem sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
fokem [note] certificate #1: intermediate certificates must be sent by the server; client
fokem [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
fokem [note] certificate #3: the subject CN is ignored by modern clients when a SAN exten
fokem [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
fokem [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
fokem [note] certificate #6: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fokem only handles dhe stats for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

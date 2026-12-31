# zodor

zodor is a Python utility that inspects TLS certificates for pfx audit issues and returns a precise exit code.

zodor - pfx audit for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, public certificate lifetimes are capped and keep getting shorter.

## Running it

```sh
python -m zodor sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
zodor [note] certificate #1: intermediate certificates must be sent by the server; client
zodor [note] certificate #2: public certificate lifetimes are capped and keep getting sho
zodor [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
zodor [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
zodor [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
zodor [pass] certificate #6: PEM bundles can hold certificates in any order, but servers 
zodor [repair] certificate #7: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zodor only handles pfx audit for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

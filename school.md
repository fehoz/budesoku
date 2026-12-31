# lejos

lejos is a Python utility that inspects color values for clut stats issues and returns a precise exit code.

lejos - clut stats for color values, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

It is easy to assume this is solved. It is not: hex colors come in 3, 4, 6 and 8 digit forms, while sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m lejos sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
lejos [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
lejos [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
lejos [pass] color #3: named CSS colors differ slightly from X11 names with the sam
lejos [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
lejos [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
lejos [note] color #6: alpha may be written as 0-1 or as a percentage
lejos [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
lejos [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
lejos [repair] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lejos only handles clut stats for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

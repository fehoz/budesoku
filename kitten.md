# huzew

I wrote huzew after the third time primaries watch in color values broke a release; it is one Python file.

huzew - primaries watch for color values, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m huzew sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
huzew [note] color #1: named CSS colors differ slightly from X11 names with the sam
huzew [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
huzew [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
huzew [pass] color #4: alpha may be written as 0-1 or as a percentage
huzew [note] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
huzew [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
huzew [pass] color #7: named CSS colors differ slightly from X11 names with the sam
huzew [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
huzew [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

huzew only handles primaries watch for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

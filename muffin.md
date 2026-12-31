# wexuc

I wrote wexuc after the third time invert lint in color values broke a release; it is one Python file.

wexuc - invert lint for color values, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m wexuc sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
wexuc [pass] color #1: alpha may be written as 0-1 or as a percentage
wexuc [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
wexuc [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
wexuc [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
wexuc [note] color #5: named CSS colors differ slightly from X11 names with the sam
wexuc [repair] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
wexuc [note] color #7: alpha may be written as 0-1 or as a percentage
wexuc [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
wexuc [note] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wexuc only handles invert lint for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

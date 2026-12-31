# fofuq

I wrote fofuq after the third time clipping trace in color values broke a release; it is one Python file.

fofuq - clipping trace for color values, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m fofuq sample.color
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
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
fofuq [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
fofuq [note] color #2: sRGB values are gamma-encoded, so averaging them darkens the
fofuq [repair] color #3: named CSS colors differ slightly from X11 names with the sam
fofuq [note] color #4: WCAG contrast uses relative luminance, not perceived lightne
fofuq [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
fofuq [pass] color #6: alpha may be written as 0-1 or as a percentage
fofuq [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
fofuq [repair] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fofuq only handles clipping trace for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

fofuq only handles clipping trace for color values. Anything else is left to other tools.

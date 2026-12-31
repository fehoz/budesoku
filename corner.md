# tuqut

tuqut is a Python utility that inspects color values for burn sort issues and returns a precise exit code.

tuqut - burn sort for color values, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m tuqut sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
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
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
tuqut [pass] color #1: named CSS colors differ slightly from X11 names with the sam
tuqut [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
tuqut [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
tuqut [pass] color #4: alpha may be written as 0-1 or as a percentage
tuqut [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
tuqut [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
tuqut [pass] color #7: named CSS colors differ slightly from X11 names with the sam
tuqut [pass] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tuqut only handles burn sort for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

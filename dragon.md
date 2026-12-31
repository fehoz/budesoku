# cufec

I wrote cufec after the third time rec2020 fix in color values broke a release; it is one Python file.

cufec - rec2020 fix for color values, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## Running it

```sh
python -m cufec sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
cufec [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
cufec [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
cufec [note] color #3: alpha may be written as 0-1 or as a percentage
cufec [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
cufec [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
cufec [pass] color #6: named CSS colors differ slightly from X11 names with the sam
cufec [note] color #7: WCAG contrast uses relative luminance, not perceived lightne
cufec [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

cufec only handles rec2020 fix for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# zupeg

zupeg is a Python utility that inspects geographic coordinates for longitude scan issues and returns a precise exit code.

zupeg - longitude scan for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m zupeg sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
zupeg [repair] point #1: ring winding order matters in GeoJSON RFC 7946
zupeg [note] point #2: distance on a sphere is not Euclidean; haversine is the usua
zupeg [note] point #3: degrees-minutes-seconds strings use several symbol conventio
zupeg [repair] point #4: polygons that cross the antimeridian need special handling
zupeg [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
zupeg [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
zupeg [note] point #7: ring winding order matters in GeoJSON RFC 7946
zupeg [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
zupeg [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zupeg only handles longitude scan for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

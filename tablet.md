# rapef

rapef is a Python utility that inspects geographic coordinates for track fix issues and returns a precise exit code.

rapef - track fix for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/budesoku/releases) and [wiki](https://github.com/fehoz/budesoku/wiki)

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m rapef sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/fehoz/budesoku
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling.

## Sample output

```
rapef [repair] point #1: distance on a sphere is not Euclidean; haversine is the usua
rapef [note] point #2: ring winding order matters in GeoJSON RFC 7946
rapef [note] point #3: WGS84 and web mercator coordinates look alike but are not in
rapef [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
rapef [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
rapef [repair] point #6: polygons that cross the antimeridian need special handling
rapef [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
rapef [note] point #8: ring winding order matters in GeoJSON RFC 7946
rapef [pass] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

rapef only handles track fix for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

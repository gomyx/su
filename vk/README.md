# vuput

I wrote vuput after the third time albers layout in geographic coordinates broke a release; it is one Python file.

vuput - albers layout for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. Degrees-minutes-seconds strings use several symbol conventions. On top of that, polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m vuput sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
vuput [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
vuput [repair] point #2: polygons that cross the antimeridian need special handling
vuput [note] point #3: ring winding order matters in GeoJSON RFC 7946
vuput [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
vuput [repair] point #5: GeoJSON puts longitude before latitude, the reverse of most 
vuput [pass] point #6: WGS84 and web mercator coordinates look alike but are not in
vuput [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
vuput [note] point #8: polygons that cross the antimeridian need special handling
vuput [note] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

vuput only handles albers layout for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

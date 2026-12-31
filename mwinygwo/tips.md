# bavot

bavot exists because harmony sweep on color values kept going wrong in our scripts.

bavot - harmony sweep for color values, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m bavot sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
bavot [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
bavot [note] color #2: hex colors come in 3, 4, 6 and 8 digit forms
bavot [pass] color #3: named CSS colors differ slightly from X11 names with the sam
bavot [repair] color #4: alpha may be written as 0-1 or as a percentage
bavot [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
bavot [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
bavot [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
bavot [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
bavot [repair] color #9: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bavot only handles harmony sweep for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

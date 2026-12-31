# sazab

sazab checks color values for munsell tally problems and prints a short, stable report you can diff in CI.

sazab - munsell tally for color values, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m sazab sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
sazab [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
sazab [note] color #2: WCAG contrast uses relative luminance, not perceived lightne
sazab [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
sazab [note] color #4: named CSS colors differ slightly from X11 names with the sam
sazab [repair] color #5: alpha may be written as 0-1 or as a percentage
sazab [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
sazab [pass] color #7: hex colors come in 3, 4, 6 and 8 digit forms
sazab [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

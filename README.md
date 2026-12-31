# bocat

bocat checks color values for xyz rubric problems and prints a short, stable report you can diff in CI.

bocat - xyz rubric for color values, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
python -m bocat sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed colors are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
bocat [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
bocat [repair] color #2: named CSS colors differ slightly from X11 names with the sam
bocat [repair] color #3: alpha may be written as 0-1 or as a percentage
bocat [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
bocat [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
bocat [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
bocat [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
bocat [repair] color #8: named CSS colors differ slightly from X11 names with the sam
bocat [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

# zoruz

I wrote zoruz after the third time superkey metrics in TOML files broke a release; it is one Python file.

zoruz - superkey metrics for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
python -m zoruz sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
zoruz [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
zoruz [repair] table #2: dotted keys and table headers can define the same table in c
zoruz [pass] table #3: integers are 64-bit, so larger values must be strings
zoruz [note] table #4: inline tables cannot span multiple lines in TOML 1.0
zoruz [note] table #5: local date-times carry no offset and are easy to misread as 
zoruz [pass] table #6: a table cannot be defined twice, even with the same keys
zoruz [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
zoruz [note] table #8: dotted keys and table headers can define the same table in c
zoruz [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

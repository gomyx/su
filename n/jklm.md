# capal

capal exists because valuelen metrics on TOML files kept going wrong in our scripts.

capal - valuelen metrics for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m capal sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
capal [repair] table #1: local date-times carry no offset and are easy to misread as 
capal [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
capal [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
capal [repair] table #4: integers are 64-bit, so larger values must be strings
capal [repair] table #5: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

capal only handles valuelen metrics for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

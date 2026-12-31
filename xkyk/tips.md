# larer

larer checks dates and durations for hhmmss review problems and prints a short, stable report you can diff in CI.

larer - hhmmss review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx larer sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, leap seconds exist in UTC but most systems ignore them.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
larer [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
larer [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
larer [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
larer [repair] timestamp #4: adding a month to January 31 has no single right answer
larer [note] timestamp #5: the IANA time zone database changes several times a year
larer [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
larer [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
larer [repair] timestamp #8: leap seconds exist in UTC but most systems ignore them
larer [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

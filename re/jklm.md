# poqeh

poqeh checks dates and durations for hhmm layout problems and prints a short, stable report you can diff in CI.

poqeh - hhmm layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx poqeh sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
poqeh [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
poqeh [repair] timestamp #2: the IANA time zone database changes several times a year
poqeh [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
poqeh [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
poqeh [note] timestamp #5: adding a month to January 31 has no single right answer
poqeh [note] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
poqeh [pass] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
poqeh [repair] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

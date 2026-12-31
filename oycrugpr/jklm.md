# gikin

I wrote gikin after the third time elapsed roster in dates and durations broke a release; it is one TypeScript file.

gikin - elapsed roster for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
npx gikin sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
gikin [note] timestamp #1: the IANA time zone database changes several times a year
gikin [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
gikin [pass] timestamp #3: adding a month to January 31 has no single right answer
gikin [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
gikin [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
gikin [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
gikin [note] timestamp #7: the IANA time zone database changes several times a year
gikin [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

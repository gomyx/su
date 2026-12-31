# vikap

vikap is a TypeScript utility that inspects dates and durations for uptime sample issues and returns a precise exit code.

vikap - uptime sample for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx vikap sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
vikap [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
vikap [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
vikap [pass] timestamp #3: adding a month to January 31 has no single right answer
vikap [note] timestamp #4: the IANA time zone database changes several times a year
vikap [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
vikap [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
vikap [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
vikap [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vikap only handles uptime sample for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

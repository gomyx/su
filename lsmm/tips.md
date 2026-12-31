# vequm

vequm exists because gram recap on measured quantities kept going wrong in our scripts.

vequm - gram recap for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx vequm sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
vequm [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
vequm [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
vequm [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
vequm [note] quantity #4: US customary and imperial gallons differ by about 20 percent
vequm [pass] quantity #5: dimensionless ratios still need a stated base to compare
vequm [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
vequm [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
vequm [note] quantity #8: floating-point rounding makes repeated unit conversion drift
vequm [repair] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

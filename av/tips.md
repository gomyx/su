# qopub

I wrote qopub after the third time mole measure in measured quantities broke a release; it is one TypeScript file.

qopub - mole measure for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qopub sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while US customary and imperial gallons differ by about 20 percent.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
qopub [repair] quantity #1: dimensionless ratios still need a stated base to compare
qopub [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
qopub [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
qopub [note] quantity #4: the abbreviation m can mean metre or minute depending on con
qopub [note] quantity #5: floating-point rounding makes repeated unit conversion drift
qopub [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
qopub [repair] quantity #7: dimensionless ratios still need a stated base to compare
qopub [note] quantity #8: US customary and imperial gallons differ by about 20 percent
qopub [note] quantity #9: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

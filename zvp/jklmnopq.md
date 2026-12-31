# tehap

tehap is a TypeScript utility that inspects measured quantities for joule coverage issues and returns a precise exit code.

tehap - joule coverage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
npx tehap sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
tehap [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
tehap [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
tehap [note] quantity #3: floating-point rounding makes repeated unit conversion drift
tehap [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
tehap [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
tehap [pass] quantity #6: dimensionless ratios still need a stated base to compare
tehap [note] quantity #7: the abbreviation m can mean metre or minute depending on con
tehap [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tehap only handles joule coverage for measured quantities. Anything else is left to other tools.

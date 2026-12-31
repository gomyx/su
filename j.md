# hovap

hovap is a TypeScript utility that inspects measured quantities for tebi leak issues and returns a precise exit code.

hovap - tebi leak for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
npx hovap sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
hovap [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
hovap [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
hovap [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
hovap [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hovap only handles tebi leak for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

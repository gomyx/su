# pebeg

pebeg exists because micro metrics on measured quantities kept going wrong in our scripts.

pebeg - micro metrics for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
npx pebeg sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
pebeg [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
pebeg [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
pebeg [note] quantity #3: the abbreviation m can mean metre or minute depending on con
pebeg [note] quantity #4: floating-point rounding makes repeated unit conversion drift
pebeg [note] quantity #5: US customary and imperial gallons differ by about 20 percent
pebeg [pass] quantity #6: dimensionless ratios still need a stated base to compare
pebeg [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pebeg only handles micro metrics for measured quantities. Anything else is left to other tools.

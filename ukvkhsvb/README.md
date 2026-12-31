# fojib

fojib checks version strings for lts coverage problems and prints a short, stable report you can diff in CI.

fojib - lts coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
npx fojib sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
fojib [repair] version #1: pre-release versions sort before the release with the same c
fojib [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
fojib [repair] version #3: leading zeros in numeric fields are invalid
fojib [repair] version #4: build metadata after + is ignored for precedence
fojib [note] version #5: numeric pre-release identifiers compare numerically, others 
fojib [pass] version #6: a leading v is common in tags but not part of the semver gra
fojib [pass] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

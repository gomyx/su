# cihot

cihot exists because beta leak on version strings kept going wrong in our scripts.

cihot - beta leak for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

The short version: leading zeros in numeric fields are invalid. Also, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx cihot sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
cihot [repair] version #1: leading zeros in numeric fields are invalid
cihot [repair] version #2: a leading v is common in tags but not part of the semver gra
cihot [note] version #3: build metadata after + is ignored for precedence
cihot [note] version #4: numeric pre-release identifiers compare numerically, others 
cihot [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
cihot [note] version #6: pre-release versions sort before the release with the same c
cihot [repair] version #7: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cihot only handles beta leak for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

cihot only handles beta leak for version strings. Anything else is left to other tools.

# rokin

rokin checks version strings for semantic hotspot problems and prints a short, stable report you can diff in CI.

rokin - semantic hotspot for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
npx rokin sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
rokin [note] version #1: build metadata after + is ignored for precedence
rokin [repair] version #2: numeric pre-release identifiers compare numerically, others 
rokin [note] version #3: leading zeros in numeric fields are invalid
rokin [note] version #4: pre-release versions sort before the release with the same c
rokin [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
rokin [note] version #6: a leading v is common in tags but not part of the semver gra
rokin [pass] version #7: build metadata after + is ignored for precedence
rokin [note] version #8: numeric pre-release identifiers compare numerically, others 
rokin [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

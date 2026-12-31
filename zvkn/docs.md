# fivec

fivec checks YAML documents for shebang triage problems and prints a short, stable report you can diff in CI.

fivec - shebang triage for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx fivec sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/su
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
fivec [note] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fivec [repair] document #2: tabs are not allowed for indentation, only spaces
fivec [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
fivec [repair] document #4: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fivec only handles shebang triage for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest document that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

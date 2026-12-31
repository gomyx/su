# degus

degus checks TLS certificates for pkcs12 overview problems and prints a short, stable report you can diff in CI.

degus - pkcs12 overview for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
python -m degus sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Public certificate lifetimes are capped and keep getting shorter. On top of that, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
degus [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
degus [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
degus [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
degus [note] certificate #4: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

degus only handles pkcs12 overview for TLS certificates. Anything else is left to other tools.

# hutag

hutag checks TLS certificates for mtls metrics problems and prints a short, stable report you can diff in CI.

hutag - mtls metrics for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m hutag sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Intermediate certificates must be sent by the server; clients rarely fetch them.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
hutag [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
hutag [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
hutag [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
hutag [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
hutag [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
hutag [pass] certificate #6: intermediate certificates must be sent by the server; client
hutag [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
hutag [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
hutag [note] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

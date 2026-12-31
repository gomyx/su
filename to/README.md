# zahaj

zahaj is a Python utility that inspects TLS certificates for handshake rubric issues and returns a precise exit code.

zahaj - handshake rubric for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m zahaj sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
zahaj [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
zahaj [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
zahaj [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
zahaj [repair] certificate #4: intermediate certificates must be sent by the server; client
zahaj [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
zahaj [note] certificate #6: public certificate lifetimes are capped and keep getting sho
zahaj [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
zahaj [pass] certificate #8: the subject CN is ignored by modern clients when a SAN exten
zahaj [repair] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

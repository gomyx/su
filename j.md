# vacuh

vacuh is a Python utility that inspects email addresses and headers for bulk checkup issues and returns a precise exit code.

vacuh - bulk checkup for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vacuh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: header lines must be folded under 998 characters. Also, plus addressing (user+tag) is supported by many providers but not all.

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
vacuh [note] address #1: header lines must be folded under 998 characters
vacuh [repair] address #2: plus addressing (user+tag) is supported by many providers bu
vacuh [pass] address #3: display names with commas must be quoted
vacuh [repair] address #4: the local part is case-sensitive by spec but almost never in
vacuh [note] address #5: a valid syntax says nothing about whether the mailbox exists
vacuh [note] address #6: internationalized addresses need SMTPUTF8 support end to end
vacuh [repair] address #7: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

vacuh only handles bulk checkup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

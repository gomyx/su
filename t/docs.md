# fofox

fofox is a Python utility that inspects email addresses and headers for relay tally issues and returns a precise exit code.

fofox - relay tally for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, display names with commas must be quoted.

## Running it

```sh
python -m fofox sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
fofox [note] address #1: plus addressing (user+tag) is supported by many providers bu
fofox [note] address #2: display names with commas must be quoted
fofox [note] address #3: internationalized addresses need SMTPUTF8 support end to end
fofox [repair] address #4: the local part is case-sensitive by spec but almost never in
fofox [pass] address #5: a valid syntax says nothing about whether the mailbox exists
fofox [pass] address #6: header lines must be folded under 998 characters
fofox [note] address #7: plus addressing (user+tag) is supported by many providers bu
fofox [note] address #8: display names with commas must be quoted
fofox [note] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fofox only handles relay tally for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

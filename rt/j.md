# bipat

bipat checks email addresses and headers for ruf listing problems and prints a short, stable report you can diff in CI.

bipat - ruf listing for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, header lines must be folded under 998 characters.

## Running it

```sh
python -m bipat sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
bipat [repair] address #1: display names with commas must be quoted
bipat [repair] address #2: header lines must be folded under 998 characters
bipat [note] address #3: the local part is case-sensitive by spec but almost never in
bipat [repair] address #4: internationalized addresses need SMTPUTF8 support end to end
bipat [repair] address #5: plus addressing (user+tag) is supported by many providers bu
bipat [note] address #6: a valid syntax says nothing about whether the mailbox exists
bipat [repair] address #7: display names with commas must be quoted
bipat [pass] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bipat only handles ruf listing for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

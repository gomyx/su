# wijib

wijib exists because reencode health on URLs kept going wrong in our scripts.

wijib - reencode health for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m wijib sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
wijib [repair] URL #1: query parameter order is not significant to most servers but
wijib [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
wijib [note] URL #3: internationalized domain names are compared in punycode form
wijib [pass] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wijib [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
wijib [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
wijib [note] URL #7: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wijib only handles reencode health for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

wijib only handles reencode health for URLs. Anything else is left to other tools.

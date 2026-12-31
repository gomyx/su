# xaxix

xaxix exists because defport findings on URLs kept going wrong in our scripts.

xaxix - defport findings for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m xaxix sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
xaxix [repair] URL #1: default ports (80, 443) are usually dropped in canonical for
xaxix [pass] URL #2: internationalized domain names are compared in punycode form
xaxix [note] URL #3: query parameter order is not significant to most servers but
xaxix [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xaxix [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
xaxix [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
xaxix [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
xaxix [note] URL #8: internationalized domain names are compared in punycode form
xaxix [repair] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xaxix only handles defport findings for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

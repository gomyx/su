# litap

litap checks Dockerfiles for devices assay problems and prints a short, stable report you can diff in CI.

litap - devices assay for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m litap sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
litap [note] instruction #1: the latest tag is mutable and breaks reproducible builds
litap [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
litap [pass] instruction #3: a .dockerignore file controls what reaches the build context
litap [note] instruction #4: build arguments declared before FROM are only visible to FRO
litap [note] instruction #5: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

litap only handles devices assay for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

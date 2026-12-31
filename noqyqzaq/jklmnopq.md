# pejoh

pejoh is a Python utility that inspects Dockerfiles for registry rating issues and returns a precise exit code.

pejoh - registry rating for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Running it

```sh
python -m pejoh sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
pejoh [note] instruction #1: build arguments declared before FROM are only visible to FRO
pejoh [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
pejoh [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
pejoh [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
pejoh [note] instruction #5: the latest tag is mutable and breaks reproducible builds
pejoh [pass] instruction #6: a .dockerignore file controls what reaches the build context
pejoh [note] instruction #7: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

# rituf

rituf exists because tty lineage on Dockerfiles kept going wrong in our scripts.

rituf - tty lineage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/su/releases) and [wiki](https://github.com/gomyx/su/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/su
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rituf sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, the latest tag is mutable and breaks reproducible builds.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
rituf [repair] instruction #1: build arguments declared before FROM are only visible to FRO
rituf [note] instruction #2: the latest tag is mutable and breaks reproducible builds
rituf [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
rituf [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
rituf [pass] instruction #5: a .dockerignore file controls what reaches the build context
rituf [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
rituf [note] instruction #7: build arguments declared before FROM are only visible to FRO
rituf [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

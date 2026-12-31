# fakuq

fakuq checks Dockerfiles for syslog review problems and prints a short, stable report you can diff in CI.

fakuq - syslog review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

It is easy to assume this is solved. It is not: each RUN line creates a layer, so cleanup in a later line does not shrink the image, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m fakuq sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
fakuq [repair] instruction #1: each RUN line creates a layer, so cleanup in a later line do
fakuq [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
fakuq [pass] instruction #3: a .dockerignore file controls what reaches the build context
fakuq [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
fakuq [pass] instruction #5: build arguments declared before FROM are only visible to FRO
fakuq [repair] instruction #6: the latest tag is mutable and breaks reproducible builds
fakuq [note] instruction #7: each RUN line creates a layer, so cleanup in a later line do
fakuq [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
fakuq [pass] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

# kofix

I wrote kofix after the third time ssh sweep in Dockerfiles broke a release; it is one Python file.

kofix - ssh sweep for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m kofix sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
kofix [pass] instruction #1: build arguments declared before FROM are only visible to FRO
kofix [note] instruction #2: a .dockerignore file controls what reaches the build context
kofix [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
kofix [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
kofix [note] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
kofix [note] instruction #6: the latest tag is mutable and breaks reproducible builds
kofix [pass] instruction #7: build arguments declared before FROM are only visible to FRO
kofix [pass] instruction #8: a .dockerignore file controls what reaches the build context
kofix [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kofix only handles ssh sweep for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

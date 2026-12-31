# saciz

saciz checks TOML files for comma survey problems and prints a short, stable report you can diff in CI.

saciz - comma survey for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m saciz sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys.

## Sample output

```
saciz [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
saciz [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
saciz [note] table #3: integers are 64-bit, so larger values must be strings
saciz [pass] table #4: dotted keys and table headers can define the same table in c
saciz [note] table #5: local date-times carry no offset and are easy to misread as 
saciz [note] table #6: a table cannot be defined twice, even with the same keys
saciz [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
saciz [note] table #8: inline tables cannot span multiple lines in TOML 1.0
saciz [pass] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

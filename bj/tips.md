# pogin

pogin checks TOML files for plussign inventory problems and prints a short, stable report you can diff in CI.

pogin - plussign inventory for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m pogin sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
pogin [repair] table #1: local date-times carry no offset and are easy to misread as 
pogin [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
pogin [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
pogin [repair] table #4: a table cannot be defined twice, even with the same keys
pogin [pass] table #5: integers are 64-bit, so larger values must be strings
pogin [repair] table #6: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pogin only handles plussign inventory for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

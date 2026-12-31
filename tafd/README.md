# zisex

I wrote zisex after the third time plussign breakdown in TOML files broke a release; it is one Python file.

zisex - plussign breakdown for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m zisex sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
zisex [repair] table #1: a table cannot be defined twice, even with the same keys
zisex [repair] table #2: inline tables cannot span multiple lines in TOML 1.0
zisex [repair] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
zisex [repair] table #4: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zisex only handles plussign breakdown for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest table that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.

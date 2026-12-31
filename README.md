# pajik

I wrote pajik after the third time sender listing in email addresses and headers broke a release; it is one Python file.

pajik - sender listing for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pajik sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
pajik [note] address #1: internationalized addresses need SMTPUTF8 support end to end
pajik [note] address #2: the local part is case-sensitive by spec but almost never in
pajik [pass] address #3: plus addressing (user+tag) is supported by many providers bu
pajik [note] address #4: display names with commas must be quoted
pajik [note] address #5: a valid syntax says nothing about whether the mailbox exists
pajik [repair] address #6: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pajik only handles sender listing for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

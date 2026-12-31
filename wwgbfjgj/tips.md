# vanuf

vanuf checks dates and durations for stopwatch overview problems and prints a short, stable report you can diff in CI.

vanuf - stopwatch overview for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx vanuf sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
vanuf [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
vanuf [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
vanuf [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
vanuf [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
vanuf [repair] timestamp #5: adding a month to January 31 has no single right answer
vanuf [note] timestamp #6: the IANA time zone database changes several times a year
vanuf [note] timestamp #7: time zone abbreviations like CST are ambiguous across region
vanuf [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
vanuf [note] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

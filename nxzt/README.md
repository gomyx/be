# vetah

vetah exists because hijri measure on dates and durations kept going wrong in our scripts.

vetah - hijri measure for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vetah sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
vetah [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
vetah [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
vetah [repair] timestamp #3: adding a month to January 31 has no single right answer
vetah [repair] timestamp #4: the IANA time zone database changes several times a year
vetah [repair] timestamp #5: leap seconds exist in UTC but most systems ignore them
vetah [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
vetah [repair] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
vetah [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
vetah [repair] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

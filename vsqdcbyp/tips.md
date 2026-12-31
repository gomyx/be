# kewim

I wrote kewim after the third time gmt rating in dates and durations broke a release; it is one TypeScript file.

kewim - gmt rating for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kewim sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, time zone abbreviations like CST are ambiguous across regions.

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
kewim [note] timestamp #1: adding a month to January 31 has no single right answer
kewim [pass] timestamp #2: time zone abbreviations like CST are ambiguous across region
kewim [note] timestamp #3: the IANA time zone database changes several times a year
kewim [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
kewim [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
kewim [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
kewim [repair] timestamp #7: adding a month to January 31 has no single right answer
kewim [pass] timestamp #8: time zone abbreviations like CST are ambiguous across region
kewim [repair] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

# pubaq

pubaq is a TypeScript utility that inspects dates and durations for leapsec health issues and returns a precise exit code.

pubaq - leapsec health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx pubaq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
pubaq [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
pubaq [note] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
pubaq [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
pubaq [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
pubaq [repair] timestamp #5: adding a month to January 31 has no single right answer
pubaq [repair] timestamp #6: the IANA time zone database changes several times a year
pubaq [pass] timestamp #7: leap seconds exist in UTC but most systems ignore them
pubaq [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
pubaq [note] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pubaq only handles leapsec health for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

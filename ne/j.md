# dakuc

dakuc exists because tebi lineage on measured quantities kept going wrong in our scripts.

dakuc - tebi lineage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx dakuc sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
dakuc [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
dakuc [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
dakuc [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
dakuc [pass] quantity #4: dimensionless ratios still need a stated base to compare
dakuc [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
dakuc [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
dakuc [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
dakuc [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
dakuc [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

dakuc only handles tebi lineage for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# qejid

qejid checks measured quantities for candela outline problems and prints a short, stable report you can diff in CI.

qejid - candela outline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx qejid sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
qejid [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
qejid [note] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
qejid [pass] quantity #3: dimensionless ratios still need a stated base to compare
qejid [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
qejid [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
qejid [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
qejid [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
qejid [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
qejid [repair] quantity #9: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qejid only handles candela outline for measured quantities. Anything else is left to other tools.

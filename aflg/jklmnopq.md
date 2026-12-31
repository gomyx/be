# moqiv

moqiv exists because fahrenheit sweep on measured quantities kept going wrong in our scripts.

moqiv - fahrenheit sweep for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx moqiv sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare.

## Sample output

```
moqiv [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
moqiv [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
moqiv [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
moqiv [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
moqiv [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
moqiv [pass] quantity #6: dimensionless ratios still need a stated base to compare
moqiv [note] quantity #7: US customary and imperial gallons differ by about 20 percent
moqiv [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
moqiv [note] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

moqiv only handles fahrenheit sweep for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

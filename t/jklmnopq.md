# namun

namun exists because mebi lineage on measured quantities kept going wrong in our scripts.

namun - mebi lineage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx namun sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare.

## Sample output

```
namun [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
namun [note] quantity #2: floating-point rounding makes repeated unit conversion drift
namun [repair] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
namun [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
namun [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
namun [pass] quantity #6: dimensionless ratios still need a stated base to compare
namun [repair] quantity #7: the abbreviation m can mean metre or minute depending on con
namun [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

namun only handles mebi lineage for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

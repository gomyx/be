# henix

I wrote henix after the third time joule ranking in measured quantities broke a release; it is one TypeScript file.

henix - joule ranking for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

Background. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx henix sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
henix [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
henix [repair] quantity #2: dimensionless ratios still need a stated base to compare
henix [note] quantity #3: US customary and imperial gallons differ by about 20 percent
henix [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
henix [note] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
henix [pass] quantity #6: the abbreviation m can mean metre or minute depending on con
henix [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
henix [note] quantity #8: dimensionless ratios still need a stated base to compare
henix [pass] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

henix only handles joule ranking for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

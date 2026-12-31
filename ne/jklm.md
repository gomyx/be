# mekec

I wrote mekec after the third time tebi glance in measured quantities broke a release; it is one TypeScript file.

mekec - tebi glance for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Running it

```sh
npx mekec sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: US customary and imperial gallons differ by about 20 percent, while Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
mekec [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
mekec [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
mekec [note] quantity #3: the abbreviation m can mean metre or minute depending on con
mekec [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
mekec [pass] quantity #5: dimensionless ratios still need a stated base to compare
mekec [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
mekec [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

mekec only handles tebi glance for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

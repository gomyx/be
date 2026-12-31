# sixem

sixem is a TypeScript utility that inspects measured quantities for ounce rubric issues and returns a precise exit code.

sixem - ounce rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Running it

```sh
npx sixem sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
sixem [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
sixem [pass] quantity #2: the abbreviation m can mean metre or minute depending on con
sixem [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
sixem [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
sixem [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
sixem [note] quantity #6: dimensionless ratios still need a stated base to compare
sixem [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

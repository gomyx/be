# cided

cided exists because psi rollup on measured quantities kept going wrong in our scripts.

cided - psi rollup for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx cided sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
cided [note] quantity #1: floating-point rounding makes repeated unit conversion drift
cided [repair] quantity #2: dimensionless ratios still need a stated base to compare
cided [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
cided [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
cided [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
cided [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cided only handles psi rollup for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

cided only handles psi rollup for measured quantities. Anything else is left to other tools.

# sefud

sefud checks YAML documents for cycle ranking problems and prints a short, stable report you can diff in CI.

sefud - cycle ranking for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sefud sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, while a document can hold several streams separated by ---.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
sefud [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
sefud [note] document #2: a document can hold several streams separated by ---
sefud [repair] document #3: tabs are not allowed for indentation, only spaces
sefud [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
sefud [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
sefud [pass] document #6: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

sefud only handles cycle ranking for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# ciwig

ciwig is a TypeScript utility that inspects YAML documents for flowmap checkup issues and returns a precise exit code.

ciwig - flowmap checkup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Running it

```sh
npx ciwig sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: a document can hold several streams separated by ---. Also, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
ciwig [pass] document #1: a document can hold several streams separated by ---
ciwig [pass] document #2: tabs are not allowed for indentation, only spaces
ciwig [repair] document #3: the Norway problem: unquoted NO, off and y become booleans u
ciwig [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
ciwig [note] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
ciwig [pass] document #6: anchors and aliases can expand exponentially (the billion la
ciwig [note] document #7: a document can hold several streams separated by ---
ciwig [pass] document #8: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

# fiqiv

I wrote fiqiv after the third time newline sweep in YAML documents broke a release; it is one TypeScript file.

fiqiv - newline sweep for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx fiqiv sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
fiqiv [repair] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fiqiv [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
fiqiv [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
fiqiv [pass] document #4: a document can hold several streams separated by ---
fiqiv [repair] document #5: tabs are not allowed for indentation, only spaces
fiqiv [repair] document #6: anchors and aliases can expand exponentially (the billion la
fiqiv [repair] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
fiqiv [repair] document #8: the Norway problem: unquoted NO, off and y become booleans u
fiqiv [pass] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

fiqiv only handles newline sweep for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

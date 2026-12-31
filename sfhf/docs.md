# hutax

hutax exists because monotonic recap on version strings kept going wrong in our scripts.

hutax - monotonic recap for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hutax sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |

## What it catches

- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
hutax [pass] version #1: a leading v is common in tags but not part of the semver gra
hutax [repair] version #2: leading zeros in numeric fields are invalid
hutax [repair] version #3: build metadata after + is ignored for precedence
hutax [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
hutax [pass] version #5: pre-release versions sort before the release with the same c
hutax [repair] version #6: numeric pre-release identifiers compare numerically, others 
hutax [repair] version #7: a leading v is common in tags but not part of the semver gra
hutax [note] version #8: leading zeros in numeric fields are invalid
hutax [repair] version #9: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

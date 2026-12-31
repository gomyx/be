# heniw

heniw is a TypeScript utility that inspects DNS records for srvport hotspot issues and returns a precise exit code.

heniw - srvport hotspot for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx heniw sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
heniw [note] record #1: wildcard records do not match names that exist with other ty
heniw [note] record #2: a CNAME cannot coexist with other records at the same name
heniw [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
heniw [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
heniw [repair] record #5: trailing dots make a name absolute; without one it may be co
heniw [repair] record #6: TXT records longer than 255 bytes are split into several str
heniw [pass] record #7: wildcard records do not match names that exist with other ty
heniw [pass] record #8: a CNAME cannot coexist with other records at the same name
heniw [note] record #9: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

heniw only handles srvport hotspot for DNS records. Anything else is left to other tools.

# kasug

kasug exists because apex lineage on DNS records kept going wrong in our scripts.

kasug - apex lineage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kasug sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
kasug [repair] record #1: a CNAME cannot coexist with other records at the same name
kasug [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
kasug [pass] record #3: SPF allows at most 10 DNS lookups during evaluation
kasug [note] record #4: trailing dots make a name absolute; without one it may be co
kasug [note] record #5: wildcard records do not match names that exist with other ty
kasug [note] record #6: TXT records longer than 255 bytes are split into several str
kasug [repair] record #7: a CNAME cannot coexist with other records at the same name
kasug [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

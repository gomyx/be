# jafog

I wrote jafog after the third time refresh quota in DNS records broke a release; it is one TypeScript file.

jafog - refresh quota for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jafog sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, wildcard records do not match names that exist with other types.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
jafog [pass] record #1: SPF allows at most 10 DNS lookups during evaluation
jafog [pass] record #2: wildcard records do not match names that exist with other ty
jafog [note] record #3: a CNAME cannot coexist with other records at the same name
jafog [pass] record #4: trailing dots make a name absolute; without one it may be co
jafog [pass] record #5: TXT records longer than 255 bytes are split into several str
jafog [repair] record #6: TTLs are cached by resolvers, so lowering one takes effect o
jafog [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
jafog [repair] record #8: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

jafog only handles refresh quota for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

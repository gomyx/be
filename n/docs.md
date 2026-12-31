# harac

I wrote harac after the third time rcode rubric in DNS records broke a release; it is one TypeScript file.

harac - rcode rubric for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx harac sample.dns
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, TXT records longer than 255 bytes are split into several strings.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
harac [repair] record #1: a CNAME cannot coexist with other records at the same name
harac [note] record #2: TXT records longer than 255 bytes are split into several str
harac [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
harac [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
harac [repair] record #5: trailing dots make a name absolute; without one it may be co
harac [note] record #6: wildcard records do not match names that exist with other ty
harac [pass] record #7: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

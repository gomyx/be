# sucal

sucal checks DNS records for csync coverage problems and prints a short, stable report you can diff in CI.

sucal - csync coverage for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Getting it

```sh
npm install github:gomyx/be
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sucal sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types.

## Sample output

```
sucal [pass] record #1: trailing dots make a name absolute; without one it may be co
sucal [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
sucal [pass] record #3: TXT records longer than 255 bytes are split into several str
sucal [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
sucal [repair] record #5: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sucal only handles csync coverage for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

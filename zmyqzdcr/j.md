# qexep

qexep is a Python utility that inspects URLs for hashbang recap issues and returns a precise exit code.

qexep - hashbang recap for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/be/releases) and [wiki](https://github.com/gomyx/be/wiki)

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m qexep sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/be
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
qexep [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
qexep [pass] URL #2: internationalized domain names are compared in punycode form
qexep [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
qexep [note] URL #4: query parameter order is not significant to most servers but
qexep [repair] URL #5: percent-encoding is case-insensitive in hex digits but many 
qexep [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
qexep [note] URL #7: default ports (80, 443) are usually dropped in canonical for
qexep [repair] URL #8: internationalized domain names are compared in punycode form
qexep [note] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qexep only handles hashbang recap for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

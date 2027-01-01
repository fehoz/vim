# vim

vim is a TypeScript utility that inspects DNS records for nsec3 grade issues and returns a precise exit code.

vim - nsec3 grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vim/releases) and [wiki](https://github.com/fehoz/vim/wiki)

## Running it

```sh
npx vim sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:fehoz/vim
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
vim [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
vim [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
vim [repair] record #3: a CNAME cannot coexist with other records at the same name
vim [pass] record #4: TXT records longer than 255 bytes are split into several str
vim [repair] record #5: trailing dots make a name absolute; without one it may be co
vim [pass] record #6: wildcard records do not match names that exist with other ty
vim [note] record #7: SPF allows at most 10 DNS lookups during evaluation
vim [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
vim [pass] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

# nawaf

Lint-style brace strip checks for UUIDs and IDs, implemented in TypeScript with zero dependencies.

Brace strip checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: byte order of UUIDs differs in some Microsoft formats. Example two: uppercase and lowercase hex forms denote the same UUID.

## Quick start

```sh
npx nawaf sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.
- The nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:tahuq/nawaf
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time.

## Example run

```
[FIXABLE] nawaf identifier=1 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] nawaf identifier=2 uppercase and lowercase hex forms denote the same UUID
[OK] nawaf identifier=3 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] nawaf identifier=4 some systems store UUIDs with braces or without hyphens
[WARN] nawaf identifier=5 the nil UUID (all zeros) often slips through validation
[FIXABLE] nawaf identifier=6 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- No release yet.

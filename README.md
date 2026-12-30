# bibum

bibum grew out of a script I kept copying between projects to handle utf16 map in JSON documents.

bibum: compact json utility for utf16 map (typescript)


## Links

- [Releases](https://github.com/tahuq/zadas/releases) and [wiki](https://github.com/tahuq/zadas/wiki)

## Why

Two details cause most bugs here. First, deeply nested arrays can exhaust a recursive parser's stack. Second, key order is not significant, so canonical output needs an explicit sort.

## Usage

```sh
npx bibum input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:tahuq/zadas
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
bibum: document 1: ok - deeply nested arrays can exhaust a recursive parser's stack
bibum: document 2: fix - key order is not significant, so canonical output needs an e
bibum: document 3: ok - duplicate object keys are legal per RFC 8259 but most parser
bibum: document 4: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
bibum: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
bibum: document 6: ok - a UTF-8 byte order mark before the first brace breaks many s
bibum: document 7: fix - deeply nested arrays can exhaust a recursive parser's stack
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

bibum only handles utf16 map for JSON documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

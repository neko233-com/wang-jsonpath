---
name: wang-jsonpath
description: "Query a bounded supported JSONPath subset in the Wang JSON value tree."
---

<!-- wang-library-agent-skill:v1 -->
# wang-jsonpath

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-jsonpath`, manifest version `0.2.0`, entry `src/JsonPath.wang`.
- Source revision: `4bb8d37ee813859fe115ced705941d01ff7dec71` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: WangJson (exact 773cb30ac82968053c8108b3193bffce6f522b84). Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/JsonPath.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `JsonPathCodec = { git = "https://github.com/neko233-com/wang-jsonpath", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import JsonPathCodec;`. Do not silently update an existing lock.

## Choose the API

Bounded read-only JSONPath subset over exact shared WangJson. Query/QueryLimited supports $, .bareKey (ASCII letters/digits/_/-), ['key'] and ["key"] with exact JSON escapes and single-quote escape, [nonnegative canonical int32 index], [*], .*, ..key, ..*. Bracket quotes retain literal dots, closing brackets, empty keys and Unicode; malformed syntax/quotes/index (negative, plus, leading zero, overflow) is rejected before traversal. No filters/slices/unions or complete JSONPath standard claim. Limits: 4096 UTF-8 path bytes, caller 1..4096 results/intermediate per step, 1..65536 total node visits, depth 0..64 for recursive descent (root depth0), steps 0..64. QueryResult.Ok/Error/Values/Visited, no partial results on refusal. Root/shared object/array members retain existing identity (no deep copy), exact null match is distinct from missing; cycle traversal bounded (does not collect cycles). First returns null for refusal/no match and Count returns0; use Query for distinction. Recursive wildcard uses preorder descendants, object order follows WangJson keys, array order preserved.

## Boundaries

- Inspect result Ok/Error; never use partial values on refusal.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/JsonPath.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/JsonPath.test.wang --strict -j 1` and `CWANG=0 wang test tests/JsonPath.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Current version0.2 source SHA256 fc6a03c6be7d38c8168e8bb4e37809239b2d5ed28490294c9fd2851ec14a58e7, exact strict19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55 root/test and 5/5 primary VM. Prior source revision historical.

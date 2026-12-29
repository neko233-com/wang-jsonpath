---
name: wang-jsonpath
description: "Query a bounded supported JSONPath subset in the Wang JSON value tree."
---

<!-- wang-library-agent-skill:v1 -->
# wang-jsonpath

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-jsonpath`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `4bb8d37ee813859fe115ced705941d01ff7dec71` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `jsonpath = { git = "https://github.com/neko233-com/wang-jsonpath", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import jsonpath;`. Do not silently update an existing lock.

## Choose the API

`Query`, `First`, `Count`

- Use explicit query result/error, distinguish missing from null; test quoted keys, wildcards, arrays and recursive descent.

## Boundaries

- Subset only; no arbitrary scripting filters or full standard guarantee. Check pinned JSON compatibility.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/JsonPath.test.wang`.
- Example from repo root: `wang test tests/JsonPath.test.wang --strict -j 1` and `wang test tests/JsonPath.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

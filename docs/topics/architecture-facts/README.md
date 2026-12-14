---
title: Architecture facts v1
summary: Encode direct imports and coverage so independent tools can replay dependency checks.
type: reference
created: 2026-12-14T10:25:00-08:00
visibility: public
version: 1
---

# Architecture facts v1

An architecture fact records what a source file imports and where that import occurs. A consumer can replay a direct dependency check from the JSON record and the same project rule without reading files or running a compiler. The [manual checks](../../../README.md) work independently.

## Equivalent imports

Suppose a project forbids direct imports from `src/domain/` into `src/adapters/`. In this illustrative snapshot the Rust file contains `use crate::adapters::tracker;` and the TypeScript file contains `import "../adapters/tracker";`. Each producer identifies the target file and the location of the import in the caller.

```json
{
  "version": 1,
  "revision": "scheduler-example-1",
  "sources": [
    {
      "path": "src/domain/job.rs",
      "coverage": "complete",
      "imports": [
        {"span": [4, 28], "specifier": "crate::adapters::tracker", "resolution": "resolved", "target": "src/adapters/tracker.rs"}
      ]
    },
    {
      "path": "src/domain/job.ts",
      "coverage": "complete",
      "imports": [
        {"span": [8, 27], "specifier": "../adapters/tracker", "resolution": "resolved", "target": "src/adapters/tracker.ts"}
      ]
    }
  ]
}
```

_Listing 1. Valid facts for two domain files. Both import the tracker adapter at distinct byte ranges._

Replay yields two violations. Report each at its importing path and span. The project supplies the layer mapping, so a consumer needs no language-specific rules to compare the paths.

## Record format

Read one UTF-8 JSON object. Check `version` before interpreting any facts. Version 1 requires exactly the fields in Table 1 at each level, with `target` conditional on resolution. Reject duplicate keys, missing or extra fields, invalid types and inconsistent records as a whole. Report the offending field and reason. No field has a default.

| Object | Field | Constraint |
| --- | --- | --- |
| Record | `version` | Integer 1 |
| Record | `revision` | Nonempty string identifying one immutable project snapshot, including resolution inputs |
| Record | `sources` | Nonempty array of source objects, one per path selected for inspection, including skipped files |
| Source | `path` | Unique project-relative path string within this record |
| Source | `coverage` | String `complete` if every direct import was examined and resolved, otherwise `partial` |
| Source | `imports` | Array of observed import objects, possibly empty |
| Import | `span` | Array of two integer byte offsets `[start, end]` with `0 <= start < end` |
| Import | `specifier` | Nonempty string containing the exact source spelling within the span |
| Import | `resolution` | String `resolved` or `unresolved` |
| Import | `target` | Required project-relative path string for `resolved`, forbidden for `unresolved` |

_Table 1. Fields in a version 1 record. Only a resolved import creates a directed edge from its enclosing source to its target._

Identify a file by revision and path. Require nonempty paths and compare them case-sensitively, using `/` between nonempty segments. Reject absolute paths, drive prefixes, backslashes and segments equal to `.` or `..`. A target can lie outside the inspected sources. Its presence conveys no evidence about its own imports.

Count bytes from zero in the original UTF-8 source, including any line endings. The end offset is exclusive. The producer must verify that the slice equals the UTF-8 bytes of the decoded specifier. The consumer checks the byte length against `end - start`. Replay depends on the producer for the original location and resolution. Array order has no effect on the result.

## Missing evidence

For the illustrative source `import "@tracker";`, a producer that cannot resolve the alias must retain the observation and mark coverage partial. A complete source containing an unresolved import is invalid.

```json
{
  "version": 1,
  "revision": "scheduler-example-2",
  "sources": [
    {
      "path": "src/domain/job.ts",
      "coverage": "partial",
      "imports": [
        {"span": [8, 16], "specifier": "@tracker", "resolution": "unresolved"}
      ]
    }
  ]
}
```

_Listing 2. Valid unresolved alias. No edge exists in the recorded evidence and the direct import check is unknown._

Apply the rule only to observations matching the requested revision and set of domain files. Ignore sources outside that scope. A missing required source, a skipped file or an incomplete scan leaves a gap. A skipped file has `partial` coverage and an empty `imports` array. Only `complete` coverage with an empty array establishes that the file has no direct imports.

Source coverage describes extraction. Rule coverage also requires enough evidence to classify each relevant import under the chosen policy. A missing or ambiguous layer for either endpoint leaves a rule evidence gap even when the source is complete. Preserve the source record unchanged. Reject invalid policies separately.

| Evidence for an applicable rule | Result | Rule coverage |
| --- | --- | --- |
| Forbidden edge, all required sources complete and no gaps | `failed` | `complete` |
| Forbidden edge and any gap | `failed` | `partial` |
| No known forbidden edge and any gap | `unknown` | `partial` |
| No forbidden edge, all required sources complete and no gaps | `passed` | `complete` |

_Table 2. Replay outcomes for the direct import rule. A gap limits what can pass while preserving demonstrated violations._

Consider Listing 1 under a different policy that recognizes only `src/adapter/**` as the adapter layer. The resolved targets under `src/adapters/` remain unclassified. Both sources are complete, yet the rule result is `unknown` with `partial` coverage. If the policy also classifies just the Rust target as an adapter, the result becomes `failed` with `partial` coverage. Classifying both targets as adapters yields `failed` with `complete` coverage.

Alternatively, request both paths in Listing 1 and omit the TypeScript source from the record. The Rust edge still proves a violation. Report `failed` with `partial` coverage, following [Decision 0001](../../adr/0001-ast-enforcement.md).

## Unsupported version

A v1 consumer rejects any other version before evaluating the rule. Listing 3 changes only the version of Listing 2.

```json
{
  "version": 2,
  "revision": "scheduler-example-2",
  "sources": [
    {
      "path": "src/domain/job.ts",
      "coverage": "partial",
      "imports": [
        {"span": [8, 16], "specifier": "@tracker", "resolution": "unresolved"}
      ]
    }
  ]
}
```

_Listing 3. Invalid input for a v1 consumer. The familiar fields do not establish compatibility._

Report unsupported version `2` and supported version `1`. Emit no facts or rule result for this record.

---
title: Project policy version 1
summary: Define layers and forbidden import directions in hexagon.toml.
type: reference
created: 2026-12-14T18:25:00+00:00
visibility: public
---

# Project policy version 1

A project declares its boundaries in `hexagon.toml`. A layer is a named group of files. In Listing 1, `src/domain/job.rs` belongs to `domain` and may not import `src/adapter/tracker.rs`. The tracker may import the job.

```toml
version = 1

[layers]
domain = ["src/domain/**"]
adapter = ["src/adapter/**"]

[[forbid]]
from = "domain"
to = "adapter"
```

_Listing 1. A complete policy protects the domain from direct imports of adapters._

This page defines the format. The analyzer described in [Decision 0001](../../adr/0001-ast-enforcement.md) is planned. You can use the [manual checks](../../../README.md) independently.

## Required fields

Each file is a UTF-8 TOML 1.0 document. Table 1 describes the decoded values. All fields are required and have no defaults.

| Field | Type | Constraint |
| --- | --- | --- |
| `version` | Integer | Only `1` is supported. Check it before interpreting the other fields. |
| `layers` | Nonempty table | Each key is a layer name matching the full ASCII pattern `[a-z][a-z0-9_-]*`. Each value is a nonempty array of path pattern strings. |
| `forbid` | Nonempty array of tables | Each table contains exactly two strings, `from` for the importing layer and `to` for the imported layer. Both must name declared layers exactly. |

_Table 1. Every import restriction refers to layers declared in the same file._

Reject malformed TOML, duplicate keys, unexpected fields, wrong types and invalid values. Repeated patterns within a layer and repeated pairs have no additional effect. A pair with equal names forbids direct imports within that layer. The project can restrict any pair of declared layers. Declaring a pair does not assign it a HEXAGON catalog rule identifier.

## Path matching

Match the entire file path relative to the directory containing `hexagon.toml`, including the extension. Use `/` between components. Compare case sensitively without Unicode normalization or filesystem lookups.

A path pattern is a relative path with two wildcard forms. A single `*` matches zero or more characters within one component, including leading dots. A whole component `**` matches zero or more complete components. For example, `src/domain/**/*.rs` matches both `src/domain/job.rs` and `src/domain/jobs/run.rs`. The pattern `src/domain/*.rs` matches only the first of those files.

Both paths and patterns must be nonempty and relative. They cannot contain drive prefixes, backslashes, NUL or components that are empty, `.` or `..`. In patterns, reject runs of two or more stars unless the entire component is `**`. All other pattern characters are literal. Stars in filenames are ordinary characters, even in runs such as `a**b`. If a file lacks a valid project-relative path, its layer is unknown.

One matching pattern suffices for membership. Count distinct layers across all patterns. No match leaves the layer unknown. Two or more matching layers invalidate the policy for the examined file set, regardless of declaration order. Check overlap on actual paths, including files with no imports.

## Import results

Evaluate each direct import from its source file to its resolved target file. Version 1 does not infer transitive imports. Table 2 applies Listing 1 to individual imports.

| Source | Target | Expected result |
| --- | --- | --- |
| `src/domain/job.rs` | `src/adapter/tracker.rs` | `failed` because the ordered pair is forbidden |
| `src/adapter/tracker.rs` | `src/domain/job.rs` | `passed` because the reverse pair is absent |
| `src/domain/job.rs` | Unresolved alias | `unknown` because the target is unresolved |
| `src/shared/time.rs` | `src/domain/job.rs` | `unknown` because the source has no layer |

_Table 2. Only a resolved import with both layers known can pass or fail the direction check._

For a valid policy, preserve confirmed violations and their source locations even when other imports are unknown. A pass requires sufficient evidence across the examined scope. A gap in required evidence without a confirmed violation leaves the result unknown.

## Invalid policies

Reject the entire policy on any error. Report the offending field or path and the reason. The following examples specify expected diagnostics for independent inputs. They illustrate the contract without prescribing command output.

```toml
version = 1
layers = { domain = ["src/domain/**"], adapter = ["src/**"] }
forbid = [{ from = "domain", to = "adapter" }]
```

_Listing 2. Overlapping layers. The path `src/domain/job.rs` matches both `adapter` and `domain`._

Narrow the adapter pattern to `src/adapter/**` to give the job a single owner.

```toml
version = 1
layers = { domain = ["src/domain/**"], adapter = ["src/adapter/**"] }
forbid = [{ from = "domain", to = "adpater" }]
```

_Listing 3. Unknown layer. The first `forbid` entry names undeclared layer `adpater` in `to`._

Correct the spelling to `adapter`. A typo in either endpoint invalidates the policy even if no imports use that layer.

```toml
version = 2
layers = { domain = ["src/domain/**"], adapter = ["src/adapter/**"] }
forbid = [{ from = "domain", to = "adapter" }]
```

_Listing 4. Unsupported version. The policy declares `2` and the supported version is `1`._

Use a policy written for version 1. Never discard an invalid restriction or fall back to an empty policy.

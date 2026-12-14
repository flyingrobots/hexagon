---
title: Law IV rule catalog
summary: Validate a version 1 catalog and classify direct imports under HEX-IV-001.
type: reference
created: 2026-12-14T18:24:21+00:00
visibility: public
---

# Law IV rule catalog

`HEX-IV-001` forbids a domain module from importing an adapter directly. An adapter may import the domain. If you cannot resolve the import, record `unknown`. This specification covers one part of [Law IV, inward dependencies](../../../README.md#iv-inward-dependencies). Use the manual checks there for transitive dependencies and decision replay.

## Catalog format

Listing 1 is the version 1 catalog. The project assigns modules to layers. The rule defines which direction violates the boundary.

```json
{
  "version": 1,
  "rules": [
    {
      "id": "HEX-IV-001",
      "law": "IV",
      "severity": "error",
      "scope": {"kind": "direct-import", "from": "domain", "forbiddenTo": "adapter"},
      "evidence": ["location", "sourceLayer", "resolvedTarget", "targetLayer"],
      "remediation": "Define a port in the domain and implement it in the adapter."
    }
  ]
}
```

_Listing 1. A valid catalog identifies the forbidden direction and the evidence needed to establish it._

Require a JSON object with integer `version` equal to `1` and a nonempty array `rules`. Every field shown is required, with no defaults. Reject unsupported versions, missing, extra or repeated fields, and incorrect types before assessing imports. For this entry, require the exact strings shown except for `remediation`, which accepts any nonblank instruction. The evidence array is an unordered set of required names, each listed once. Severity `error` describes a confirmed violation. It does not determine whether evidence is sufficient.

## Rule identity

An ID consists of `HEX-IV-` and three decimal digits from `001` through `999`. The `IV` segment must match the law. Only `HEX-IV-001` is defined here. Reject undefined IDs and duplicate IDs across the entire catalog, even when entries differ only in wording.

```json
{
  "version": 1,
  "rules": [
    {
      "id": "HEX-IV-001",
      "law": "IV",
      "severity": "error",
      "scope": {"kind": "direct-import", "from": "domain", "forbiddenTo": "adapter"},
      "evidence": ["location", "sourceLayer", "resolvedTarget", "targetLayer"],
      "remediation": "Move provider access behind a domain port."
    },
    {
      "id": "HEX-IV-001",
      "law": "IV",
      "severity": "error",
      "scope": {"kind": "direct-import", "from": "domain", "forbiddenTo": "adapter"},
      "evidence": ["location", "sourceLayer", "resolvedTarget", "targetLayer"],
      "remediation": "Implement the domain port in the adapter."
    }
  ]
}
```

_Listing 2. Reject this catalog because both entries claim the same ID._

Check proposed IDs against previous catalogs, including retired entries. Never reassign an ID, even across format versions. A change to the law, forbidden direction, scope or evidence needed for a verdict requires a fresh ID. Wording edits retain the ID so historical results remain comparable.

## Import examples

Each illustrative case in Listing 3 covers one direct import at one revision. The location identifies the importing file and line. The project classifies each endpoint as `domain` or `adapter`. Treat an unclassified endpoint as missing evidence. A resolved target must identify one module unambiguously. The alias in the last case supplies only the spelling of the import.

```json
[
  {
    "location": "adapter/store.ts:2", "sourceLayer": "adapter",
    "resolvedTarget": "domain/plan.ts", "targetLayer": "domain",
    "expected": "passed"
  },
  {
    "location": "domain/plan.ts:7", "sourceLayer": "domain",
    "resolvedTarget": "adapter/store.ts", "targetLayer": "adapter",
    "expected": "failed"
  },
  {
    "location": "domain/plan.ts:9", "sourceLayer": "domain",
    "specifier": "@storage", "resolvedTarget": null, "targetLayer": null,
    "expected": "unknown"
  }
]
```

_Listing 3. The reverse import passes, the forbidden import fails and the unresolved alias leaves a gap._

For each import, first check every required fact. Missing, ambiguous or conflicting evidence gives `unknown`. With complete evidence, report `failed` at the source location if both layers match the forbidden direction. Otherwise report `passed` for that import.

For an applicable rule, report `passed` only when coverage of the declared scope is complete and every import passes. A gap without a confirmed violation gives `unknown`. Combining all three cases yields `failed` with `partial` coverage. Keep the violation at line 7 and the unresolved alias at line 9. If the rule is inapplicable, state the reason as required by the [evidence limits](../../adr/0001-ast-enforcement.md#evidence-limits).

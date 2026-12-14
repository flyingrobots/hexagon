---
title: Enforce architectural boundaries with syntax and dependency analysis
summary: Define the scope and evidence limits of the planned HEXAGON analyzer.
type: decision
status: accepted
created: 2026-12-14T17:38:00+00:00
visibility: public
---

# 0001. Enforce architectural boundaries with syntax and dependency analysis

We will build a standalone `hexagon check` command for Rust and TypeScript.
This decision establishes the design. The [six laws](../../README.md)
remain usable without installing the command.

## Problem

A scheduler can produce the right answer in a test while importing a
specific tracker's client into its domain core. A dependency check can
catch that coupling. Proving that another tracker works requires running
the scheduler with an alternative adapter.

## Decision

Projects will declare architectural boundaries in `hexagon.toml`.
For example, a project can forbid its domain code from importing adapters.
The project owns the mapping from source paths to layers. HEXAGON owns the
meaning of the rules and how to report their results.

Language frontends will parse source into abstract syntax trees (ASTs)
and extract facts such as imports, references and source locations.
When a rule requires a resolved symbol or a transitive dependency, the
frontend must supply that evidence or report the gap. Evaluate Tree-sitter
and compiler integrations against fixtures before choosing a parser.

A deterministic core will evaluate normalized facts against the declared
boundaries. The core must run on recorded inputs without a compiler,
filesystem, clock, network or companion service. A thin Wesley CLI
frontend will handle user interaction and Parley-vous invocation records.
An optional Axio adapter may consume the versioned findings.

### Evidence limits

A result applies to a rule, revision and declared scope. A clean scan
cannot certify an entire law. Table 1 identifies where other evidence
is needed.

| Law | Static question | Further evidence |
| --- | --- | --- |
| I | Does a required dependency pull in a companion product? | Run the standalone use case in isolation. |
| II | Does a consumer import private implementation code? | Implement the contract from its publication. |
| III | Does a domain interface expose a concrete adapter type? | Substitute an independent adapter. |
| IV | Can a domain module reach a forbidden provider? | Replay decisions with supplied observations. |
| V | Do manifests require coordinated versions? | Upgrade one product and test compatibility. |
| VI | Does a decision branch on producer identity? | Compare equivalent guarantees under the same trust policy. |

_Table 1. Static findings guide a project assessment. Each law also has a behavioral check._

Report a demonstrated violation as failed. Report a satisfied rule as
passed only within its examined scope and with sufficient coverage.
Missing required facts yield unknown. An inapplicable rule requires an
explicit reason. Preserve confirmed violations even when coverage is partial.
A producer name alone warrants inspection and cannot establish favoritism.

### Repository boundaries

Keep the doctrine, rule catalog, policy and findings contracts, independent
fixtures, analyzer and its own conformance checks here. Each rule needs a
stable identifier, a link to its law, evidence requirements and examples
of both permitted and forbidden behavior.

Adopters own project boundaries, exceptions and behavioral tests.
Axio evaluates acceptance policy. S.L.A.P.S. schedules work. Baton presents
results. None is required to interpret a HEXAGON finding.

## First implementation test

Start with Law IV. Use matching Rust and TypeScript fixtures to exercise
a forbidden domain-to-adapter import, a permitted reverse import and an
unresolved alias. Expect a failure with the offending source location,
a pass for the declared import rule and an unknown result respectively.
Replay the normalized facts without either frontend and compare findings.

Apply the rule to HEXAGON itself, then try it on S.L.A.P.S., Axio,
Taskalisk and Baton. Record gaps before expanding the rule catalog.

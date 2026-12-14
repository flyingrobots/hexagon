---
title: HEXAGON
summary: Six architectural laws for building products that work alone and interoperate by contract.
type: reference
created: 2026-12-14T17:34:48+00:00
visibility: public
---

# HEXAGON

*Independent by design. Interoperable by contract.*

HEXAGON is the architectural doctrine for the FlyingRobots ecosystem.
Its six laws let a user adopt one product, replace an integration, or
upgrade a component without committing to the entire ecosystem.
There is nothing to install.

Imagine a scheduler that reads a plan from a project tracker.
Can someone write a plan by hand, disconnect the network, and still ask
the scheduler which tasks are ready? If the scheduler needs the tracker's
private database to answer, the integration has become a prerequisite.

## The six laws

Each law pairs a requirement with a way to test it. The examples use the
same scheduler so you can see where each responsibility belongs.

### I. Standalone first

A product must deliver a meaningful result without requiring a companion
product. Ordinary libraries and build tools are allowed.

**Check.** Install the scheduler in a clean environment. Give it a local
plan where task B depends on unfinished task A. Only A should be ready.
A working help screen alone would establish very little.

### II. Contracts over products

Products must interoperate through published, versioned contracts that
others can implement independently. Document the wire format and its
meaning separately from any generated bindings.

**Check.** Ask someone to produce the same plan using only the contract.
If they need the tracker's source to discover which way a dependency
points, the contract is incomplete.

### III. Replaceable adapters

An adapter translates between a particular product and a shared contract.
Another conforming adapter must be able to take its place.

**Check.** Read equivalent plans through a file adapter and a tracker
adapter. Compare ready tasks and reasons for blocked tasks. Replacing the
adapter must leave the scheduling rules intact.

### IV. Inward dependencies

The domain core must remain independent of the implementations that
perform external work. Keep network calls, storage, process execution
and clock reads outside deterministic decisions.

**Check.** Inspect the core's dependency graph for direct and transitive
imports of provider implementations. Replay a decision with the plan,
observations and evaluation time supplied as data. It must produce the
same answer without contacting a provider.

### V. Independent evolution

Each product must support independent installation, testing, release
and upgrade. Integrations must declare supported contract versions
and reject unsupported versions explicitly.

**Check.** Upgrade the scheduler alone. Replay a plan from a supported
older producer. Then supply an unsupported version and verify that the
scheduler explains the refusal. An empty ready list would hide the error.

### VI. Conformance over allegiance

Independent implementations that meet the same contract and provide
equivalent guarantees must receive equivalent treatment.

**Check.** Give a built-in adapter and an independently written adapter
the same valid and invalid plans. Compare decisions under the same trust
policy. Neither adapter may skip validation because of who maintains it.

## Apply HEXAGON to a project

Start with one useful user outcome and the integration most likely to
become mandatory. Record the results so another maintainer can repeat
the assessment.

1. Pin the project revision, this document's commit and the contract versions.
2. Describe the standalone outcome and the inputs needed to reproduce it.
3. Run the six checks against that outcome. Record the expected result,
   actual result and evidence for each law.
4. Mark missing evidence as unverified. Explain any inapplicable check
   and identify the next experiment for each unresolved question.

A successful fixture establishes what happened for that case. State the
limits of the assessment when publishing the result.

## Automated checks

Today the checks above are manual. [The enforcement decision](docs/adr/0001-ast-enforcement.md)
describes the planned analyzer and the limits of its findings.

## Origin and changes

This edition adapts [section 4 of Axio's ratified founding design][origin]
for use across projects. Axio remains the historical source of the six laws.

When proposing a change, include a concrete failure, an observable check
and the impact on existing adopters. Record decisions that change the
meaning of a law in an architectural decision record.

[origin]: https://github.com/flyingrobots/axio/blob/6d41181c2ad3429d0ba02501c623b27b34770839/docs/rfc/founding/Ratified%20Ridition%E2%84%A2.md#4-hexagon

## License

[Apache License 2.0](LICENSE)

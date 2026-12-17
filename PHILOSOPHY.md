# Philosophy — Semantic Refactoring

[日本語](PHILOSOPHY.ja.md)

## Motivation

Continuous feature additions accumulate not only essential complexity but also accidental complexity and environmental dependencies arising from development history. Direct AI-assisted code translation can inherit too much of the existing structure. We propose extracting the essential meaning of an implementation and replacing the implementation while preserving that meaning.

## Three artifacts

- Source code: the current implementation and actual behavior.
- Semantic specification (MODULE.md): intended functionality, external contracts, constraints, invariants, errors and side effects.
- Tests: evidence that implementation conforms to intent.

Distinguish observed behavior from intended behavior. Do not legitimize bugs by documenting them as requirements. Natural language alone cannot guarantee strict equivalence; supplement it with formal contracts or machine-readable schemas where appropriate.

## Incremental adoption and cost

Do not assume a complete rewrite. Introduce semantic specifications only for modules already undergoing modification, preserving external interfaces. Use ordinary patches for minor changes and rebuild only when structural problems justify it. Specification extraction, validation and maintenance also incur costs, so benefits must be measured.

## Bidirectional synchronization and minimality

Changes may begin in code or in specifications. Reflect only approved semantic changes in specifications, not internal implementation changes. Do not constrain decisions that can reasonably be made during reimplementation. Semantic analysis of Git diffs assists but does not replace independent tests and review.

## Deferred language binding

Explore functionality in Python and migrate to Rust or another language when appropriate. Rather than translating code literally, build an idiomatic implementation from contracts and specifications. Validate numerical precision, exceptions, ordering, ABI and boundary costs. Measure performance instead of assuming improvements.

## Public release and specification distribution

Separate personal-environment implementations from public-release requirements. Evaluate hardcoded paths, endpoints, credentials, GPUs and other dependencies; configure or abstract only what is necessary.

In the future, software could be distributed as behavioral specifications, contracts and conformance tests alongside source code and binaries. Users' AI agents could generate implementations suited to their environments. We tentatively call this Specification Distribution. Generative Installation is a future concept, not a current feature of this skill. Reproducibility, safety, auditability, generation costs, responsibility and licensing remain open challenges.

## Evaluation plan

Compare direct AI-assisted Python-to-Rust translation against Rust reconstruction through semantic specifications using the same Python module. Measure behavioral conformance, code complexity, dependency count, performance, memory, AI token usage, rework and specification maintenance costs.

This proposal relates to software reengineering, specification-driven development, model-driven development and incremental replacement. Its novelty and advantages have not been established; it is not presented as a proven new method.

> With every refactoring, accumulate not only software but also the knowledge required to reconstruct it.

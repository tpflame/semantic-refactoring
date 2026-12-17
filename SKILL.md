---
name: semantic-refactoring
description: Refactor, simplify, extract behavioral specifications, rebuild or migrate software modules while preserving intended behavior. Use for technical debt, portability, Python-to-Rust migration, public-release preparation and code/spec synchronization. Prefer incremental changes over unnecessary rewrites.
metadata:
  version: "0.1.0"
---
# Semantic Refactoring

## Purpose
Separate essential behavioral specifications from existing implementations, reducing accidental complexity and environmental dependencies while preserving functionality and external contracts. Treat source code as the current implementation, MODULE.md as intended behavior, and tests as evidence of conformance. Either code or specification may be edited first, but never silently change intended contracts.

## 1. Select a mode
Honor the user's chosen mode. Otherwise select the least costly mode that meets the goal and briefly explain why.

| Mode | When | Action |
|---|---|---|
| PATCH | Local correction | Minimal change and semantic impact check |
| REFACTOR | Structural improvement in the same language | Scoped specification extraction and incremental improvement |
| EXTRACT | Specification recovery only | Produce specifications and validation plan without changing implementation |
| REBUILD | Existing structure obstructs improvement | Redesign from specification, contracts and tests |
| MIGRATE | Language, OS, runtime or distribution migration | Implement and validate for the target environment |

Choose REBUILD/MIGRATE only when explicitly requested or authorized. Do not require full specification extraction for minor edits. Profile first when performance is the goal.

## 2. Scope and baseline
- Inspect project instructions, target modules, existing specifications, tests, public APIs, callers, configuration and dependencies. Avoid indiscriminately reading the entire repository.
- Protect existing working-tree changes. Do not overwrite, commit, perform destructive migrations, transmit data externally or publish without authorization.
- Run available baseline tests first; record results and known failures. Capture legacy behavior with characterization tests when useful.
- Never copy production data or secrets into specifications or tests. Isolate tests with side effects.

## 3. Extract semantic specifications
For REFACTOR/EXTRACT/REBUILD/MIGRATE, extract only what the task requires. Reuse existing specifications instead of duplicating them.
- Document purpose, required behavior, inputs/outputs, errors, state transitions, invariants, side effects, security, performance and dependencies.
- Distinguish intended requirements, observed behavior, uncertainties, known defects and replaceable implementation choices. Cite relevant files, symbols or tests for important findings.
- Report conflicts with existing contracts or specifications. Do not legitimize bugs or assert unknown intent.
- Classify environmental dependencies as essential, configurable, adaptable or candidates for removal. Preserve dependencies necessary for compatibility.
- Keep MODULE.md concise; add machine-readable contracts or supporting material only when necessary. See [assets/MODULE.template.md](assets/MODULE.template.md).

## 4. Implementation
PATCH: Make the smallest correction; do not mechanically create new documentation.
REFACTOR: Improve structure through small changes while preserving external contracts. If rebuilding becomes necessary, explain the reason and impact; do not silently expand scope.
EXTRACT: Do not change source code. Produce verified specifications, unresolved questions and a validation plan. Add tests only with user authorization.
REBUILD/MIGRATE: Design from specifications and contracts. Retain the old implementation as a comparison baseline; avoid inheriting unnecessary internal structure. Consult legacy code where compatibility or constraints require it. Read [references/migration.md](references/migration.md) only when needed.

In every mode, avoid excessive abstraction, additional dependencies and unrelated changes. Obtain user approval before changing external contracts, performing irreversible data changes, weakening security guarantees or substantially expanding scope. Explicitly plan migrations for public API changes.

## 5. Validate
- Run existing, characterization, contract, boundary, error and relevant integration tests. Compare old and new implementations with identical inputs, including side effects, persistence and exceptions.
- Compare nondeterministic behavior using invariants or tolerances. Do not require reproduction of known bugs.
- Use independent expected values. Never weaken tests to legitimize implementation changes. Explain test changes associated with approved specification changes.
- Measure performance or portability under reproducible conditions when relevant. Report unrun tests, untested environments and remaining discrepancies. Passing tests do not prove complete semantic equivalence.
- Do not switch over or delete the old implementation while significant discrepancies remain unresolved.

## 6. Bidirectional synchronization
Review the diff and classify changes as internal implementation, correction toward specification, intended specification change or unclear intent.
- Do not update semantic specifications for internal changes or corrections toward existing specifications.
- Minimally update specifications and tests only for approved changes to behavior, contracts or guarantees.
- Report unclear changes or contradictions rather than automatically adjusting specifications.
- Prefer minimal changes even when implementing from specifications; full regeneration is unnecessary.
- Synchronization is a completion criterion for the current task, not permission to install automatic hooks or persistent monitoring.

## 7. Completion report
Briefly report the selected mode and rationale, scope, specification changes, preserved/changed contracts, test results, remaining risks and unverified items. Report comparative performance, complexity, dependency counts or AI costs only when actually measured.

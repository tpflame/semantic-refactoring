# Semantic Refactoring

[日本語 README](README.ja.md) · [Philosophy](PHILOSOPHY.md) · [設計思想](PHILOSOPHY.ja.md)

An Agent Skill for incremental, specification-aware software refactoring and migration.

**Preserve intended behavior, not accidental implementation complexity.**

Extract language-independent behavioral specifications from existing code and redesign only the modules that need it. Continue ordinary development while preparing for future language migrations, environment changes and public distribution.

## Installation

For Codex, place this repository under the project's `.agents/skills/semantic-refactoring` directory:

```sh
git clone https://github.com/tpflame/semantic-refactoring.git .agents/skills/semantic-refactoring
```

For other Agent Skills-compatible agents, follow their skill installation instructions. The English skill at the repository root is the default; Japanese translations are provided separately.

## Usage

| Mode | Purpose |
|---|---|
| PATCH | Minor changes and semantic impact checks |
| REFACTOR | Structural improvement while preserving external contracts |
| EXTRACT | Extract specifications without changing code |
| REBUILD | Reconstruct from specifications and tests |
| MIGRATE | Migrate language or execution environment |

Example:

> Use the semantic-refactoring skill in MIGRATE mode to migrate the aggregation module from Python to Rust. Preserve its existing API and run differential tests.

## Files

- [Skill](SKILL.md)
- [Module specification template](assets/MODULE.template.md)
- [Migration guide](references/migration.md)
- [Philosophy](PHILOSOPHY.md)

## Status

v0.1.0 — experimental. Comparative agent experiments, performance measurement and token-cost evaluation have not yet been conducted. Passing tests does not prove complete semantic equivalence.

## License

See the repository's LICENSE file if present. Public visibility alone does not grant permission to modify or redistribute.

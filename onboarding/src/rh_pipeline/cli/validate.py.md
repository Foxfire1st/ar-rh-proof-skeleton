# src/rh_pipeline/cli/validate.py

## Governing Overview

[Repository overview](../../../overview.md)

## Purpose

Provides the thin `rh-validate` command-line entry point composing repository JSON schema validation with optional paired-memory Concept Card, Lean-anchor, Level-1 jargon and XML-parsed SVG asset checks.

## Code Commentary

`_build_parser` defines `rh-validate --repo <path> [--memory <path>]`. `main(argv=None)` fails immediately with `cli-missing-repo` (exit 1) when `--repo` is not a directory, then runs `validate_repo_artifacts(repo_root)` and `_run_memory_checks(repo_root, memory_root)`. `run_memory_checks(repo_root, memory_root)` exposes a public delegating wrapper over `_run_memory_checks` so regression tests can assert the full paired-memory concept, Level-1 jargon and SVG asset checks directly without shelling out to the CLI. When `--memory` is omitted, `_run_memory_checks` prints `INFO: memory checks skipped (no --memory path)` and runs only schema validation; when `--memory` does not exist as a directory, it emits `cli-missing-memory` (exit 1); once `memory_root.is_dir()` succeeds, it runs `validate_svg_assets(docs_root)` and merges `svg_findings` into every return path: when `<memory>/docs/concepts` has no regular `*.md` cards, it prints an explicit informational skip note and returns `svg_findings` plus `validate_explainer_docs(docs_root, registry={})`; otherwise it runs `validate_concept_corpus`, short-circuits before `validate_explainer_docs` whenever any `concept-term-collision` finding is present (returning `concept_findings` plus `svg_findings` cleanly instead of raising `ValueError` inside `_build_term_matcher`), and otherwise runs `validate_explainer_docs` and returns all three finding tuples. All findings across gates are merged, sorted canonically, printed as `rule:path:line:message` with exit 1, or `OK: rh-validate passed (0 findings).` with exit 0. Limits: read-only CLI that writes no files; if `docs/concepts` is a regular file rather than a directory, `has_cards` evaluates false and prints the unpopulated-corpus INFO note rather than invoking `validate_concept_corpus`'s `concept-dir` error.

## Relationships

Registered as `rh-validate` in [package metadata](../../../pyproject.toml.md) and invoked before `pytest` by [the quality runner](../../../scripts/check-quality.sh.md). Delegates to [artifact schema validation](../validate/schemas.py.md), [Concept Card corpus validation](../validate/concepts.py.md), [explainer jargon validation](../validate/jargon.py.md), [XML-parsed SVG asset validation](../validate/svg.py.md) and [ValidationFinding](../models/validation.py.md). Verified by [validator CLI tests](../../../tests/unit/test_validate_cli.py.md) and invoked directly via `run_memory_checks` by [live explainer-corpus invariant tests](../../../tests/unit/test_post_13b_corpus_invariants.py.md).

## Evidence

- main parses --repo and optional --memory, runs schema and memory gates, prints canonically sorted rule:path:line:message findings and returns exit code 0 or 1. [1]
- `run_memory_checks` exposes a public delegating wrapper over `_run_memory_checks` so regression tests can validate the paired memory corpus directly without invoking the CLI subprocess. [3]

- `_run_memory_checks` handles omitted, missing, unpopulated and populated memory roots with explicit INFO notes, runs `validate_svg_assets(docs_root)` across all valid-memory branches, enforces strict `docs/` scoping and short-circuits cleanly on `concept-term-collision` before jargon matching. [2]

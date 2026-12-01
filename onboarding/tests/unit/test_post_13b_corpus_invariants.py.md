# tests/unit/test_post_13b_corpus_invariants.py

## Governing Overview

[Repository overview](../../overview.md)

## Purpose

Verifies live paired-memory explainer corpus invariants: full `rh-validate` memory-check pass (zero schema, collision, `$`-in-attribute or jargon-before-reveal findings), Stage 05–07 thesis-spine anchoring, Stage 05–07 Level-1 quantitative ledger token preservation, and exact VitePress sidebar-to-corpus slug equality.

## Code Commentary

`_resolve_live_memory_root` resolves the paired memory tree from `RH_MEMORY_ROOT` when set (returning `None` if `docs/concepts/` is absent) or otherwise selects the first sorted sibling `memory-*` directory containing `docs/concepts/`; `_live_memory_root` calls `pytest.skip` when no live memory root is available so standalone code-repository CI stays green. Four regression tests run against the live memory corpus: `test_live_corpus_passes_full_validate_memory_checks` calls `run_memory_checks(REPO_ROOT, memory_root)` and asserts zero findings; `test_stage_05_07_threads_the_thesis_spine` parses `{{concept:<slug>|...}}` directives across `05_determinant`, `06_one_lift` and `07_congruences` and asserts each stage reveals at least two of `riemann-hypothesis`, `critical-line` and `dirichlet-l-function` while the block reveals all three; `test_stage_05_07_level1_ledgers_keep_exact_quantitative_tokens` asserts exact Stage 05 completion-cost (`2 x_1^2 b^2`, `4d/b^2`, `\le\; d b`, `8 x_1^2 d`), Stage 06 idle-direction (`k = r + 1 - m`, `D.\mathrm{directionAmount}`, `6\,\mathrm{denominatorBudget}`) and Stage 07 Vandiver-box (`h_2^{22}`, `evenClasses`, `\ell^\nu`) LaTeX tokens remain present; and `test_vitepress_sidebar_matches_final_card_corpus` regex-scans `/concepts/<slug>` links in `site/docs/.vitepress/config.mts` and asserts exact set equality with `docs/concepts/*.md` stems. Limits: all four tests skip via `pytest.skip` when no paired memory root is present, and sidebar-link extraction regex-scans raw `config.mts` text without parsing TypeScript syntax.

## Relationships

Calls `run_memory_checks` in [the validator CLI](../../src/rh_pipeline/cli/validate.py.md) and checks live sidebar alignment against [VitePress config](../../site/docs/.vitepress/config.mts.md). Complements [concept corpus alignment tests](test_concept_corpus_alignment.py.md) and [validator CLI tests](test_validate_cli.py.md) by pinning full memory validation plus Stage 05–07 thesis-spine and ledger invariants across the live paired corpus.

## Evidence

- `_resolve_live_memory_root` and `_live_memory_root` locate `RH_MEMORY_ROOT` or a sibling `memory-*` directory with `docs/concepts/` and skip cleanly via `pytest.skip` when no live memory corpus is available. [1]
- Verifies the live paired memory corpus passes `run_memory_checks(REPO_ROOT, memory_root)` with zero validation findings. [2]
- Verifies Stages 05–07 each reveal at least two thesis anchors and collectively reveal `riemann-hypothesis`, `critical-line` and `dirichlet-l-function`. [3]
- Verifies Stages 05–07 retain exact completion-cost, idle-direction and Vandiver-box quantitative LaTeX tokens. [4]
- Verifies `site/docs/.vitepress/config.mts` `/concepts/<slug>` sidebar links match the live `docs/concepts/*.md` stem set with zero missing or extra slugs. [5]

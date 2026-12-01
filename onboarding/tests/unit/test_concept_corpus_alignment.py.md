# tests/unit/test_concept_corpus_alignment.py

## Governing Overview

[Repository overview](../../overview.md)

## Purpose

Verifies VitePress path-keyed multi-sidebar structure (`'/stages/'`, `'/concepts/'`, `'/'`, 16 collapsed groups), `/concepts/<slug>` link uniqueness and new-card registration (`riemann-hypothesis`, `poincare-map`), `validate_concept_corpus` cross-card term/alias collision detection vs clean fixtures, and bidirectional alignment between `site/docs/.vitepress/config.mts` and live `docs/concepts/*.md`.

## Code Commentary

`_extract_sidebar_concept_slugs` parses `/concepts/<slug>` links from `site/docs/.vitepress/config.mts` using `_CONCEPT_LINK_RE` (excluding the `/concepts/` index entry). Four tests run unconditionally in standalone CI: verifying `config.mts` defines a path-keyed `sidebar: {` object with `'/stages/':`, `'/concepts/':`, and `'/':` keys, 16 `collapsed: true` groups, unique `/concepts/<slug>` links and `riemann-hypothesis`; checking non-empty unique sidebar concept slugs including `riemann-hypothesis` and `poincare-map`; verifying `validate_concept_corpus` flags cross-card alias-vs-term collisions with `concept-term-collision` on the later sorted card (`concepts/beta-card.md`); and verifying a non-colliding two-card fixture passes with zero findings using `_write_minimal_card`. A fifth test uses `_resolve_live_memory_root` (checking `RH_MEMORY_ROOT` first, then sibling `memory-*` directories with `docs/concepts/`) and skips via `pytest.skip` when no live memory tree is available; when available, it runs `validate_concept_corpus` against the live corpus, asserts zero `concept-term-collision` and zero total findings, and asserts exact set equality between `docs/concepts/*.md` slugs and `config.mts` sidebar slugs. Limits: `_extract_sidebar_concept_slugs` and `test_vitepress_config_uses_path_keyed_multi_sidebar` regex/substring-scan raw `config.mts` text without parsing TypeScript syntax, and `_resolve_live_memory_root` returns `None` (causing a skip) if `RH_MEMORY_ROOT` points to a path lacking `docs/concepts/`.

## Relationships

Guards [VitePress config](../../site/docs/.vitepress/config.mts.md) sidebar structure and alignment and exercises `validate_concept_corpus` in [Concept Card corpus validation](../../src/rh_pipeline/validate/concepts.py.md). Complements unit-level Concept Card parser and validator tests in [test_validate_concepts.py](test_validate_concepts.py.md) without growing that file.

## Evidence

- Asserts `site/docs/.vitepress/config.mts` registers non-empty unique `/concepts/<slug>` links including `riemann-hypothesis` and `poincare-map`. [1]
- Verifies `validate_concept_corpus` emits `concept-term-collision` findings when one card's alias collides with another card's canonical term. [2]
- Verifies `validate_concept_corpus` returns both cards with zero findings on a clean non-colliding fixture. [3]
- Verifies zero `concept-term-collision` findings, zero total findings, and exact slug equality between live `docs/concepts/*.md` and `site/docs/.vitepress/config.mts` when a paired memory root is available. [4]

- Verifies `site/docs/.vitepress/config.mts` uses a path-keyed multi-sidebar (`'/stages/'`, `'/concepts/'`, `'/'`) with 16 `collapsed: true` groups and unique `/concepts/<slug>` links. [5]

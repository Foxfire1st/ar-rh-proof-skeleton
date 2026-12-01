# tests/unit/test_site_compiler.py

## Governing Overview

[Repository overview](../../overview.md)

## Purpose

Unit-tests Phase 4 static-site Markdown transforms, legacy/condensed `VerificationBanner` `repo-layout` rendering, landing-page 8-pillar proof roadmap, conditional flagship asset and `proof-journey` rendering, deterministic first-use-stage Concept Index grouping, SVG `<title>`/`visual_alt` threading, fail-closed SVG/corpus compilation, deterministic output, managed-directory stale pruning, `.vitepress/` preservation, backtick-preserving stage titles, concept H1 deduplication and `rh-build-site` CLI exit codes.

## Code Commentary

Constructs an isolated synthetic repository and memory corpus via `_make_fixture(..., condensed: bool = False)` (audit status, Stage 00 DAG, two Lean skeleton files, a valid XML SVG asset with `<title>`/`<desc>`, two Concept Cards and Stage 00 overview, plus `_add_roadmap_stages` extending the DAG with Stages 01 and 02). Covers `normalize_base_url`, `expand_concept_directives` (including math, balanced braces, custom display text, HTML escaping, code/math exemptions and 9 parametrized fail-closed malformed/unknown directive cases), `split_zoom_levels`, `render_page_glossary`, `render_verification_banner` and end-to-end `compile_site` `repo-layout="legacy"` vs `repo-layout="condensed"` rendering, end-to-end deterministic `compile_site` with stale pruning and `.vitepress/` survival, fail-closed zero-write error paths (`missing_ver`, `missing_dag`, `commit_mismatch`, `unknown_slug`, `missing_asset`, `bad_node`, plus `glimpse_latex`, `term_display_latex`, `variant_collision`, and sub-10.5px SVG assets), `rh-build-site` exit codes `0`/`1`, stage-title backtick preservation plus concept-body H1 deduplication, landing-index 8-pillar roadmap rendering both without `proof-journey.md` (landmark counts, `Skeleton extracted — essay upcoming` / `Upcoming` statuses, zero unpublished-stage links) and with `proof-journey.md` + `main-theorems.md` (intro and roadmap surfacing of `proof-journey`, absence of `## Landmark Pages`, and compact `**Start here:**` concept summary), conditional landing flagship `assets/proof-architecture-8-pillars.svg` embedding rewritten to `/assets/...`, deterministic first-use-stage Concept Index grouping with `## General` fallback for unreferenced cards, SVG `<title>` and `visual_alt` override threading into both concept figures and `<ConceptHover visual-alt>`, and stage mini-map SVG rendering across all 41 live DAG nodes plus synthetic XML escaping (`MINIMAP_PATH_CHAR_BUDGET` middle-ellipsis truncation, untruncated `<title>` tooltips, unique per-stage marker IDs and unique per-node `clipPath` IDs).

## Relationships

Verifies [markdown_transforms.py](../../src/rh_pipeline/site/markdown_transforms.py.md), [renderers.py](../../src/rh_pipeline/site/renderers.py.md), [compiler.py](../../src/rh_pipeline/site/compiler.py.md), [XML-parsed SVG validator](../../src/rh_pipeline/validate/svg.py.md) and [the site-builder CLI](../../src/rh_pipeline/cli/build_site.py.md), executed by [the quality runner](../../scripts/check-quality.sh.md).

## Evidence

- Markdown transform tests verify base-URL normalization, directive expansion/escaping/code-and-math exemptions, 9 parametrized fail-closed malformed/unknown directives, `<ZoomTabs>` splitting and static page glossary rendering. [1]
- End-to-end compiler tests verify byte-identical determinism, repo-layout="legacy" banner rendering, managed-directory stale pruning with .vitepress/ preservation, dual asset emission, Lean anchors, backlinks, backtick-preserving stage titles and concept H1 deduplication. [2]
- Fail-closed and CLI tests prove zero-write refusal across six invalid-input cases and `rh-build-site` exit codes 0 and 1. [3]
- Verifies render_verification_banner and compile_site emit repo-layout="legacy" when verification digests exist and repo-layout="condensed" when they are None. [4]

- Verifies landing-index 8-pillar proof roadmap ordering, extracted landmark counts, unpublished-stage status fallbacks without dead links, conditional `proof-journey` surfacing in intro/roadmap, absence of `## Landmark Pages`, and compact `**Start here:**` concept summary. [5]
- Verifies `compile_site` fails closed with zero writes on `glimpse_latex`, `term_display_latex` and `variant_collision` negative fixtures, and checks all 41 live minimap nodes plus XML escaping for character-budget truncation, full `<title>` tooltips and unique marker/`clipPath` IDs. [6]
- Verifies conditional base-rewritten landing flagship embedding, deterministic first-use-stage Concept Index grouping with `General` fallback, SVG `<title>` and `visual_alt` threading into figures and `<ConceptHover>`, and fail-closed zero-write refusal on sub-floor SVG assets. [7]

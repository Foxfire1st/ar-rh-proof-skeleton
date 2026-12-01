# tests/unit/test_validate_svg.py

## Governing Overview

[Repository overview](../../overview.md)

## Purpose

Unit-tests the XML-parsed SVG asset quality gate, CSS/SVG font-size cascade resolution, metadata extraction, exact-key temporary allowlist enforcement, and live-vs-synthetic stale-allowlist behavior.

## Code Commentary

Exercises `parse_svg`, `extract_svg_title`, `validate_svg_assets`, `MINIMUM_FONT_SIZE`, `DEFAULT_FONT_SIZE`, and `SVG_ALLOWLIST` across 13 test functions (16 collected pytest items). Verifies metadata extraction and the `16.0px` default on unstyled `<text>`, four parametrized inline `style` vs `font-size` attribute precedence cases around the `10.5px` floor, `<style>` `.class` over `text` element precedence (including un-namespaced `<svg>` roots and compound `text.class` selectors), `<g>` ancestor inheritance and nested `<tspan>` overrides, structural findings (`svg-title`, `svg-desc`, `svg-viewbox`, `svg-duplicate-id`, `svg-parse`), exact `assets/<file>.svg` key matching rather than basename matching, hard `svg-allowlist-stale` findings when allowlisted entries pass `>= 10.5px` or go missing from a live corpus carrying `_LIVE_CORPUS_MARKER`, synthetic-fixture exemption when `_LIVE_CORPUS_MARKER` is absent, and pinned constants (`10.5`, `16.0`, `6` Stage 06-07 allowlist entries).

## Relationships

Verifies [XML-parsed SVG asset validator](../../src/rh_pipeline/validate/svg.py.md), executed by [the quality runner](../../scripts/check-quality.sh.md).

## Evidence

- Verifies metadata extraction, `16.0px` default, inline `style` > `font-size` attribute cascade, `<style>` `.class`/compound `tag.class`/`tag` rules (namespaced and un-namespaced), and `<g>`/`<tspan>` inheritance. [1]
- Verifies structural `svg-title`, `svg-desc`, `svg-viewbox`, `svg-duplicate-id` and `svg-parse` findings plus `extract_svg_title` fallback behavior. [2]

- Verifies exact `assets/<file>.svg` allowlist matching, hard `svg-allowlist-stale` findings for passing or missing live-corpus entries, synthetic-fixture silence without `_LIVE_CORPUS_MARKER`, and pinned floor/default/6-entry Stage 06-07 allowlist counts. [3]

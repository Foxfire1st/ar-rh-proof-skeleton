# tests/unit/test_validate_svg.py

## Governing Overview

[Repository overview](../../overview.md)

## Purpose

Unit-tests the XML-parsed SVG asset quality gate, CSS/SVG font-size cascade resolution, metadata extraction, and strict zero-exemption enforcement across all SVG asset paths.

## Code Commentary

Exercises `parse_svg`, `extract_svg_title`, `validate_svg_assets`, `MINIMUM_FONT_SIZE`, and `DEFAULT_FONT_SIZE` across 13 test functions (16 collected pytest items). Verifies metadata extraction and the `16.0px` default on unstyled `<text>`, four parametrized inline `style` vs `font-size` attribute precedence cases around the `10.5px` floor, `<style>` `.class` over `text` element precedence (including un-namespaced `<svg>` roots and compound `text.class` selectors), `<g>` ancestor inheritance and nested `<tspan>` overrides, structural findings (`svg-title`, `svg-desc`, `svg-viewbox`, `svg-duplicate-id`, `svg-parse`), strict zero-exemption enforcement across all six `FORMER_ALLOWLIST_KEYS` Stage 06-07 paths and nested asset subdirectories, absence of any `SVG_ALLOWLIST` attribute on `rh_pipeline.validate.svg`, empty-result handling on passing or absent `docs/assets/` trees, and pinned `MINIMUM_FONT_SIZE` (`10.5`) and `DEFAULT_FONT_SIZE` (`16.0`) constants.

## Relationships

Verifies [XML-parsed SVG asset validator](../../src/rh_pipeline/validate/svg.py.md), executed by [the quality runner](../../scripts/check-quality.sh.md).

## Evidence

- Verifies metadata extraction, `16.0px` default, inline `style` > `font-size` attribute cascade, `<style>` `.class`/compound `tag.class`/`tag` rules (namespaced and un-namespaced), and `<g>`/`<tspan>` inheritance. [1]
- Verifies structural `svg-title`, `svg-desc`, `svg-viewbox`, `svg-duplicate-id` and `svg-parse` findings plus `extract_svg_title` fallback behavior. [2]

- Verifies strict zero-exemption enforcement on all six former Stage 06-07 allowlist keys and nested asset paths, absence of `SVG_ALLOWLIST` on `rh_pipeline.validate.svg`, clean handling of passing or absent asset trees, and pinned `MINIMUM_FONT_SIZE` (`10.5`) / `DEFAULT_FONT_SIZE` (`16.0`) constants. [3]

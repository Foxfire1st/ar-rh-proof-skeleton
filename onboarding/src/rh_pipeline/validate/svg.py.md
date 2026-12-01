# src/rh_pipeline/validate/svg.py

## Governing Overview

[Repository overview](../../../overview.md)

## Purpose

Provides the XML-parsed SVG asset quality gate and `<title>` metadata extractor for `<memory>/docs/assets/**/*.svg`, enforcing well-formed `<svg>` XML, finite positive `viewBox`, non-empty `<title>` and `<desc>`, unique element `id` attributes, a `10.5px` authored text font-size floor, and an exact-keyed temporary allowlist that fails hard on stale entries.

## Code Commentary

`parse_svg(text)` parses SVG markup via `xml.etree.ElementTree.fromstring` using namespace-agnostic `_local_name` matching (so namespaced and un-namespaced `<svg>` roots behave identically), raising `SvgParseError` on malformed XML or a non-`<svg>` root, and returns a frozen `SvgDocument` holding direct-child `<title>` and `<desc>` text (`_title_or_desc`), a validated 4-number finite positive `viewBox` (`_parse_view_box`), all element `id` attributes, and every resolved `<text>`/`<tspan>` authored font size (`_resolve_text_sizes`). `extract_svg_title(text)` wraps `parse_svg(text).title`, returning `None` when absent or unparseable. `_resolve_text_sizes` collects `<style>` blocks across the tree (`_collect_css_rules`, stripping `/*...*/` comments and matching `.class`, compound `tag.class`, and bare `tag` selectors) and walks the document depth-first resolving each element's font size in exact precedence order: inline `style` (`_inline_style_font_size`) > `font-size` attribute (`_parse_size`) > `<style>` CSS rule (`_css_font_size`, where `.class` and `tag.class` beat bare `tag`) > inherited ancestor size > `DEFAULT_FONT_SIZE` (`16.0px`) on `<text>` and `<tspan>`. `validate_svg_assets(docs_root)` returns `()` when `docs/assets/` is absent, otherwise scans every `docs/assets/**/*.svg` and emits canonically sorted line-`0` `ValidationFinding`s for `svg-read`, `svg-parse`, `svg-viewbox`, `svg-title`, `svg-desc`, `svg-duplicate-id`, `svg-font-size` (when non-allowlisted `minimum_font_size() < MINIMUM_FONT_SIZE` = `10.5`), and hard `svg-allowlist-stale` findings whenever any of the six exact Stage 06-07 `assets/<filename>.svg` keys in `SVG_ALLOWLIST` already meets `10.5px` or is missing from a live corpus identified by `_LIVE_CORPUS_MARKER` (`assets/proof-architecture-8-pillars.svg`). Limits: parses only numeric/`px` `font-size` values and simple `.class`/`tag.class`/`tag` selectors; checks only direct `<svg>` children for `<title>`/`<desc>`; skips font-size checks for SVGs with no `<text>`/`<tspan>` nodes; synthetic fixtures lacking `_LIVE_CORPUS_MARKER` do not emit missing-entry stale findings.

## Relationships

Uses [ValidationFinding](../models/validation.py.md) (`ValidationFinding`, `sort_findings`). Invoked by [the validator CLI](../cli/validate.py.md) (`_run_memory_checks`) and [the static site compiler](../site/compiler.py.md) (`compile_site` fail-closed gate and `_asset_titles` via `extract_svg_title`). Verified by [SVG validator tests](../../../tests/unit/test_validate_svg.py.md) and [site compiler tests](../../../tests/unit/test_site_compiler.py.md).

## Evidence

- `parse_svg` parses namespaced or un-namespaced `<svg>` XML into `SvgDocument` with finite positive `viewBox`, direct-child `<title>`/`<desc>`, element `id`s and resolved text sizes, and `extract_svg_title` returns the first non-empty `<title>` or `None`. [1]
- `_collect_css_rules`, `_css_font_size` and `_resolve_text_sizes` resolve `<text>`/`<tspan>` font sizes via inline `style` > `font-size` attribute > `<style>` `.class`/`tag.class`/`tag` rules > ancestor inheritance > `16.0px` `DEFAULT_FONT_SIZE`. [2]

- `validate_svg_assets`, `_document_findings` and `_stale_allowlist_findings` enforce `svg-read`, `svg-parse`, `svg-viewbox`, `svg-title`, `svg-desc`, `svg-duplicate-id`, `svg-font-size` (`10.5px` floor) and hard `svg-allowlist-stale` findings against the exact-keyed 6-entry Stage 06-07 `SVG_ALLOWLIST` guarded by `_LIVE_CORPUS_MARKER`. [3]
